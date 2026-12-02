# SIMAEP

Sistema de monitoramento ambiental para salas de aula. Mede temperatura, umidade, qualidade do ar, luminosidade e nível de ruído com ESP32, e exibe os dados em dashboards Grafana para apoiar pedidos de melhoria estrutural nas escolas.

Este repositório contém a infraestrutura do servidor. O firmware do ESP32 será adicionado em etapa seguinte.

## Componentes

- TimescaleDB (PostgreSQL 17): armazenamento das leituras
- Grafana: dashboards e alertas
- Mosquitto (broker MQTT): recebe as mensagens dos dispositivos
- Telegraf: lê as mensagens MQTT e grava no TimescaleDB

Os serviços rodam em Docker Compose. O banco não expõe porta para fora da rede interna, e o Mosquitto está acessível apenas de dentro do servidor (127.0.0.1).

Fluxo dos dados:

    dispositivo -> Mosquitto -> Telegraf -> TimescaleDB -> Grafana

## Como subir

Requisitos: Docker e Docker Compose.

1. Copie o arquivo de exemplo e preencha as senhas:

       cp .env.example .env

2. Suba os serviços:

       docker compose up -d

3. Acesse o Grafana em http://IP_DO_SERVIDOR:3000 com o usuário `admin` e a senha definida em `GRAFANA_ADMIN_PASSWORD`.

4. Cadastre o data source PostgreSQL com host `timescaledb:5432`, banco e usuário definidos no `.env`, SSL desabilitado e a opção TimescaleDB ativada.

## Tópicos MQTT

Formato do tópico:

    simaep/<escola>/<sala>/<dispositivo>/leituras

Exemplo de payload (JSON):

    {"temperatura": 26.1, "umidade": 58, "qualidade_ar": 3300, "luminosidade": 1700, "ruido": 44.2}

Os campos escola, sala e dispositivo são extraídos do tópico pelo Telegraf e gravados como colunas da tabela `leituras`.

## Observações

- O arquivo `.env` contém as senhas e não é versionado.
- As variáveis `POSTGRES_*` e `GF_SECURITY_ADMIN_*` só são lidas na primeira inicialização. Alterá-las depois não muda um banco ou Grafana já criados.
