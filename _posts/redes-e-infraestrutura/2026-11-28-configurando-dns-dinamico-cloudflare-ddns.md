---
title: Configurando DNS dinâmico na Cloudflare utilizando o Cloudflare DDNS
author: "Renato Monteiro Batista"
date: 2026-11-28 00:00:00 -0300
category: [redes-e-infraestrutura]
layout: post
revisao: 2026-11-28
keywords: cloudflare, ddns, dns dinamico, dynamic dns, python, ipv4, ipv6, api token, cron, crontab, windows, linux, vpn, ip dinamico
description: Procedimento para instalar, configurar e automatizar a atualização de registros DNS A e AAAA na Cloudflare utilizando o Cloudflare DDNS em Linux, Windows e macOS.
---

O objetivo deste artigo é demonstrar o procedimento para instalação e configuração do [Cloudflare DDNS](https://github.com/rmbinformatica/cloudflare-ddns), ferramenta desenvolvida pela RMB Informática que permite atualizar automaticamente registros DNS na Cloudflare a partir do endereço IP público da conexão à internet.

O procedimento é particularmente útil quando precisamos acessar remotamente um servidor ou estabelecer uma conexão VPN em um ambiente que possui endereço IP público dinâmico.

Neste artigo utilizaremos a versão 1.2.0 da ferramenta.

## Pré-requisitos

* Python 3.10 ou superior instalado no computador que executará o script.
* Um domínio cujo DNS seja gerenciado pela Cloudflare.
* Acesso ao painel da Cloudflare com permissão para gerenciar os registros DNS e criar um API Token.
* Conectividade HTTPS com a API da Cloudflare e os serviços de descoberta do endereço IP público.
* Git instalado (caso deseje baixar a ferramenta utilizando o comando git clone).

> ##### ATENÇÃO
>
> A utilização de DNS dinâmico não resolve problemas relacionados ao CGNAT. Se você pretende disponibilizar um serviço para acesso externo, verifique se a conexão possui um endereço público acessível e se as regras de firewall e redirecionamento de portas permitem o acesso. Em IPv6, verifique também se o endereço detectado corresponde ao endereço do equipamento que deverá receber as conexões.
{: .block-danger }

## 1. Baixar e instalar a ferramenta

O código-fonte está disponível gratuitamente no [repositório Cloudflare DDNS no GitHub](https://github.com/rmbinformatica/cloudflare-ddns).

Você pode baixar o arquivo ZIP utilizando a opção **Code → Download ZIP** no GitHub e descompactá-lo em um diretório de sua preferência.

Caso possua o Git instalado, execute:

```bash
git clone https://github.com/rmbinformatica/cloudflare-ddns.git
cd cloudflare-ddns
```

### 1.1 Linux e macOS

Recomendo utilizar um ambiente virtual do Python para instalar a dependência da ferramenta sem interferir nos pacotes do sistema operacional.

Dentro do diretório cloudflare-ddns, execute:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp config.example.ini config.ini
chmod 600 config.ini
```

Em distribuições Linux baseadas em Debian, caso não possua o módulo venv instalado, instale o pacote python3-venv utilizando o gerenciador de pacotes da distribuição.

### 1.2 Windows

Abra o PowerShell no diretório cloudflare-ddns e execute:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item config.example.ini config.ini
```

Nos exemplos a seguir utilizaremos o comando python. Caso esteja utilizando o ambiente virtual do Windows sem ativá-lo, substitua python por .\.venv\Scripts\python.exe.

Para verificar a versão do Cloudflare DDNS:

```bash
python cloudflare_ddns.py --version
```

## 2. Obter o Zone ID no Cloudflare

1. Acesse o [painel da Cloudflare](https://dash.cloudflare.com/).
2. Selecione o domínio cujo DNS deseja gerenciar.
3. Acesse **Overview** (Visão geral).
4. Localize o campo **Zone ID** na área de informações da API e copie seu valor.

O Zone ID é um identificador de 32 caracteres hexadecimais. Não confunda o Zone ID com o Account ID.

## 3. Criar um Scoped API Token no Cloudflare

Embora o script possua compatibilidade com a Global API Key, recomendo que seja utilizado um API Token com permissões restritas à zona DNS que desejamos administrar.

1. Acesse [My Profile → API Tokens](https://dash.cloudflare.com/profile/api-tokens).
2. Clique em **Create Token**.
3. Localize o template **Edit zone DNS** e clique na opção para utilizá-lo.
4. Informe um nome para identificação do token, por exemplo Cloudflare DDNS.
5. Em **Permissions**, configure a seguinte permissão:

   | Categoria | Recurso | Permissão |
   | --- | --- | --- |
   | Zone | DNS | Edit |

6. Em **Zone Resources**, configure **Include → Specific zone** e selecione o domínio desejado.
7. Avance para o resumo, confira as permissões e clique em **Create Token**.
8. Copie o token gerado e armazene-o em local seguro.

> ##### ATENÇÃO
>
> Como o objetivo é atualizar o DNS quando o endereço IP da conexão mudar, não restrinja o token ao endereço IP público atual através da opção Client IP Address Filtering. Ao mudar de endereço IP o script poderia perder o acesso à API.
>
> A permissão DNS Edit abrange os registros DNS da zona selecionada. Não conceda acesso a todas as zonas se você precisa atualizar apenas um domínio. O token é uma credencial e não deve ser publicado ou compartilhado.
{: .block-danger }

## 4. Configurar o arquivo config.ini

Abra o arquivo config.ini criado anteriormente em um editor de textos e substitua seu conteúdo pelo exemplo abaixo, adaptando as informações ao seu ambiente.

### 4.1 Configurando um registro IPv4

```ini
[vpn_ipv4]
zone_id = SEU_ZONE_ID
record_id =
host_record = vpn.example.com
api_token = SEU_API_TOKEN
```

* zone_id: informe o identificador obtido na etapa 2.
* record_id: identificador do registro DNS. Pode ser deixado em branco ou omitido.
* host_record: nome DNS completo do registro que deseja atualizar.
* api_token: informe o token gerado na etapa 3.

O nome da seção deve terminar com ipv4 para registros A ou ipv6 para registros AAAA, a menos que seja utilizado o parâmetro record_type para indicar explicitamente o tipo.

> ##### DICA
>
> A partir da versão 1.2.0 não é necessário obter previamente o Record ID. O script pode localizar o registro pelo nome e tipo. Caso exista mais de um registro correspondente, será necessário informar o ID exato para evitar a alteração do registro errado.
{: .block-tip }

### 4.2 Configurando IPv4 e IPv6 simultaneamente

Caso seu ambiente possua conectividade IPv4 e IPv6 e você queira atualizar ambos os registros DNS de um mesmo nome, utilize duas seções no arquivo:

```ini
[vpn_ipv4]
zone_id = SEU_ZONE_ID
host_record = vpn.example.com
api_token = SEU_API_TOKEN

[vpn_ipv6]
zone_id = SEU_ZONE_ID
host_record = vpn.example.com
api_token = SEU_API_TOKEN
```

É possível adicionar quantas seções forem necessárias, inclusive para diferentes domínios e contas da Cloudflare. Basta informar em cada seção o Zone ID e as credenciais correspondentes.

Observe que todos os registros de uma mesma família IP receberão o endereço público detectado a partir do computador que executa o script. Para atualizar registros de diferentes localidades que possuem conexões à internet distintas, execute o script em cada localidade com sua respectiva configuração.

### 4.3 Utilizando variáveis de ambiente (opcional)

Caso não queira armazenar o token diretamente no INI, substitua a linha api_token pela linha api_token_env:

```ini
[vpn_ipv4]
zone_id = SEU_ZONE_ID
host_record = vpn.example.com
api_token_env = CLOUDFLARE_API_TOKEN
```

Neste caso, CLOUDFLARE_API_TOKEN é o **nome da variável de ambiente**, não o token.

No Linux ou macOS, utilizando Bash, defina a variável na sessão atual sem exibir o token na tela:

```bash
read -r -s -p "API Token: " CLOUDFLARE_API_TOKEN
echo
export CLOUDFLARE_API_TOKEN
```

No PowerShell:

```powershell
$secret = Read-Host "API Token" -AsSecureString
$env:CLOUDFLARE_API_TOKEN = [System.Net.NetworkCredential]::new("", $secret).Password
```

Utilize apenas uma das opções: api_token ou api_token_env. Se optar pela variável de ambiente, certifique-se de disponibilizá-la também ao processo que será executado pelo agendador de tarefas. O script não carrega arquivos .env automaticamente.

### 4.4 Como obter o Record ID (opcional)

Caso necessite do identificador de um registro DNS específico, execute o script auxiliar disponibilizado juntamente com a ferramenta:

```bash
python get-record-id.py
```

Informe o Zone ID, o nome DNS completo, o tipo do registro (A ou AAAA) e o API Token. O token será solicitado sem ser exibido na tela.

Exemplo de saída (valores fictícios):

```text
Record ID: 00000000000000000000000000000001
Tipo: A | Nome: vpn.example.com | IP: 192.0.2.10
```

Copie o identificador exibido e informe-o no campo record_id da seção correspondente do arquivo INI. Se houver vários resultados, confira também o IP atual para identificar o registro correto.

{% include gads.html %}

## 5. Testar o funcionamento do script

Inicialmente vamos executar o script em modo de simulação:

```bash
python cloudflare_ddns.py --dry-run -v
```

O script realizará a consulta do endereço IP público e do registro DNS na Cloudflare, porém não realizará nenhuma alteração.

Caso o registro já exista e o resultado da simulação esteja correto, execute:

```bash
python cloudflare_ddns.py
```

O script só realizará a atualização do registro se o endereço IP cadastrado for diferente do endereço IP detectado. As demais propriedades, como TTL e status do proxy, serão preservadas.

### 5.1 Criando automaticamente um registro que não existe

Caso você ainda não tenha criado o registro DNS na Cloudflare, utilize o parâmetro --create-record.

Primeiro simule:

```bash
python cloudflare_ddns.py --create-record --dry-run
```

Estando tudo correto, execute:

```bash
python cloudflare_ddns.py --create-record
```

O registro será criado se não existir. Caso já exista um único registro correspondente, será atualizado normalmente. Novos registros são criados com TTL automático e proxy desativado (DNS only).

O script não altera o arquivo config.ini. Você pode manter record_id vazio e deixar que o próprio script localize o registro nas próximas execuções.

> ##### NOTA
>
> O modo dry-run permite verificar as consultas e as alterações previstas, mas não testa efetivamente a permissão de escrita na API. Erros de credenciais, autorização ou comunicação não serão interpretados como ausência de registro.
{: .block-tip }

## 6. Automatizar a execução do script

Não é necessário manter o script em execução permanentemente. Basta configurar o sistema operacional para executá-lo periodicamente.

### 6.1 Linux (cron)

Considerando que a ferramenta esteja instalada em /opt/cloudflare-ddns e que tenha sido criado o ambiente virtual .venv, edite o crontab do usuário que deverá executar o script:

```bash
crontab -e
```

Para executar o script a cada cinco minutos, adicione a seguinte linha:

```cron
*/5 * * * * /opt/cloudflare-ddns/.venv/bin/python /opt/cloudflare-ddns/cloudflare_ddns.py --config /opt/cloudflare-ddns/config.ini --log-file /opt/cloudflare-ddns/ddns.log
```

Adapte os caminhos conforme a localização da sua instalação. O usuário deverá possuir permissão de leitura no arquivo de configuração e de escrita no arquivo de log.

Para verificar a configuração do crontab:

```bash
crontab -l
```

Para acompanhar os logs:

```bash
tail -f /opt/cloudflare-ddns/ddns.log
```

Caso deseje utilizar outro intervalo de execução, utilize nosso [Gerador Online de Crontab](https://rmbinformatica.com.br/crontab/).

### 6.2 Windows (Agendador de Tarefas)

Considerando que a ferramenta esteja instalada em C:\cloudflare-ddns:

1. Abra o Agendador de Tarefas do Windows (taskschd.msc).
2. Clique em **Criar Tarefa** e atribua o nome Cloudflare DDNS.
3. Na aba **Disparadores**, crie um disparador diário, habilite a repetição a cada cinco minutos e defina a duração como indefinidamente.
4. Na aba **Ações**, adicione uma ação do tipo Iniciar um programa e preencha os campos conforme o exemplo:

   | Campo | Valor |
   | --- | --- |
   | Programa/script | C:\cloudflare-ddns\.venv\Scripts\python.exe |
   | Adicionar argumentos | "C:\cloudflare-ddns\cloudflare_ddns.py" --config "C:\cloudflare-ddns\config.ini" --log-file "C:\cloudflare-ddns\ddns.log" |
   | Iniciar em | C:\cloudflare-ddns |

5. Na aba **Configurações**, selecione a opção para não iniciar uma nova instância da tarefa se a anterior ainda estiver em execução.
6. Salve a tarefa e execute-a manualmente para testar seu funcionamento.
7. Verifique o arquivo ddns.log.

A tarefa não necessita de privilégios administrativos, desde que o usuário possua as permissões necessárias nos arquivos. Para executar mesmo sem uma sessão interativa, configure a opção correspondente na aba Geral.

### 6.3 macOS

Você pode utilizar cron, seguindo o mesmo procedimento descrito para Linux e adaptando os caminhos absolutos da instalação, ou criar uma tarefa através do launchd.

## 7. Outros parâmetros úteis

Para consultar todos os parâmetros disponíveis:

```bash
python cloudflare_ddns.py --help
```

Para utilizar outro arquivo de configuração:

```bash
python cloudflare_ddns.py --config cliente01.ini
```

Para processar somente uma seção:

```bash
python cloudflare_ddns.py --section vpn_ipv4
```

Para processar mais de uma seção:

```bash
python cloudflare_ddns.py -s vpn_ipv4 -s vpn_ipv6
```

Para aumentar o timeout HTTP para 20 segundos e registrar os logs em um arquivo:

```bash
python cloudflare_ddns.py --timeout 20 --log-file ddns.log
```

### Códigos de saída

Caso deseje integrar o script a uma ferramenta de monitoramento, os seguintes códigos de saída podem ser utilizados:

| Código | Significado |
| --- | --- |
| 0 | Todas as seções selecionadas foram processadas com sucesso. |
| 1 | Pelo menos uma seção apresentou erro operacional. |
| 2 | Erro de configuração global, inicialização ou parâmetros inválidos. |

No Bash utilize echo $? imediatamente após a execução. No PowerShell utilize $LASTEXITCODE.

## Solução de problemas

### HTTP status 401 ou 403

* Verifique se o API Token foi informado corretamente e se está válido.
* Confirme se o token possui a permissão Zone:DNS:Edit para a zona informada no INI.
* Verifique se existem restrições de endereço IP ou de validade no token.
* Caso utilize api_token_env, confira se a variável existe no ambiente do processo.

### DNS record not found

Verifique se host_record corresponde ao nome DNS completo e se o tipo de registro está correto. Caso o registro ainda não exista, utilize --create-record conforme a etapa 5.1.

### Multiple matching DNS records

Execute get-record-id.py, identifique o registro correto e informe o seu ID no campo record_id.

### Could not discover a valid public IPv4/IPv6 address

Verifique se o computador possui conectividade com a internet utilizando a família IP correspondente e se consegue acessar os serviços externos de descoberta do endereço IP.

### Could not read configuration file

Verifique se o arquivo config.ini está no diretório de trabalho atual e se o usuário possui permissão de leitura. Para evitar problemas com tarefas agendadas, utilize o parâmetro --config com o caminho absoluto do arquivo.

### O registro DNS está atualizado, mas não consigo acessar o serviço

Verifique se o serviço está em execução e se o firewall permite a conexão. Em IPv4, verifique também se existe CGNAT ou necessidade de redirecionamento de portas. Para serviços como VPN e SSH, confira se o registro deve estar configurado como DNS only na Cloudflare.

## Veja também

* [Cloudflare DDNS - repositório oficial](https://github.com/rmbinformatica/cloudflare-ddns)
* [Documentação completa do Cloudflare DDNS em português](https://github.com/rmbinformatica/cloudflare-ddns/blob/main/README.md)
* [Cloudflare - Create API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)
* [Gerador Online de Crontab](https://rmbinformatica.com.br/crontab/)
