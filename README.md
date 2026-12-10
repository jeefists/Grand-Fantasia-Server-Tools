# Grand Fantasia Server Tools

Scripts para instalação, configuração e gerenciamento de servidores privados de Grand Fantasia em ambiente Linux.
VERSÃO 0.74 SERVER E CLIENT 

## Arquivos disponíveis

- `install`: instalador automatizado do servidor.
- `server`: script para iniciar, parar, reiniciar e verificar os serviços.

## Preparação

Coloque os arquivos originais do servidor no diretório:

```bash
/opt/gf_server
```

O instalador utiliza esses arquivos para realizar a configuração. Não é necessário instalar manualmente o Apache ou PostgreSQL: o instalador realiza o download e a configuração dessas dependências.

## Instalação

Execute o instalador como superusuário:

```bash
sudo ./install
```

Durante a instalação, será possível selecionar o usuário Linux responsável pela manutenção do servidor.

### Modos disponíveis

- **full:** realiza a instalação completa, incluindo Apache, PHP, PostgreSQL, bancos de dados e configurações. Pode recriar os bancos de dados, substituindo os existentes.
- **db:** realiza somente a instalação e configuração dos bancos de dados.
- **patch:** atualiza os endereços IP interno e externo e modifica os binários WorldServer e ZoneServer conforme a configuração escolhida.
- **external:** atualiza o IP externo e realiza as modificações necessárias nos binários.
- **local:** atualiza o IP interno e realiza as modificações necessárias nos binários.

**Atenção:** o modo `full` pode substituir os bancos de dados existentes. Faça backup antes de utilizá-lo.

## Gerenciamento do servidor

Utilize o script `server` com o usuário Linux responsável pela manutenção:

```bash
./server start
./server stop
./server restart
./server status
```

## Arquivos originais

Este repositório contém somente os scripts `install` e `server`. Os binários, arquivos SQL, configurações e demais arquivos originais precisam ser obtidos separadamente.

- **Arquivos do servidor:*https://forum.ragezone.com/threads/grand-fantasia-ver-074-751-761-release-auto-install-client-en-us.1211596/* 
- **Outros arquivos necessários:*https://discord.gg/cE3PXgQ6zd* 

## Créditos

Créditos ao grupo **GF pServer**, da comunidade Discord, e ao perfil **Soras2**, no RageZone, pela disponibilização dos arquivos originais utilizados como base para este projeto.