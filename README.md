# BBytes Enterprise IT Lab · Aula 04

**Help Desk com GLPI** · Miguel Nanga Manuel

Nesta etapa configurei prazos de suporte, acompanhei o servidor Ubuntu e testei a recuperação de dados numa base separada. No fim, verifiquei o acesso pelo Windows 10.

| Ambiente | Componentes |
|---|---|
| Servidor | Ubuntu Server, Apache, PHP-FPM e MariaDB |
| Cliente | Windows 10 em VirtualBox |
| Sites de laboratório | `bbytes.test` e `glpi.bbytes.test` |

## Galeria técnica

45 capturas em nove etapas. Cada secção destaca uma imagem e inclui ligações para toda a sequência. Mantive os números de origem e as vistas repetidas. A sequência recebida salta de 106 para 108. Ocultei contactos e cookies nas cópias para publicação.

### 01 · Níveis de serviço

Configurei 30 minutos para assumir um ticket de prioridade alta e quatro horas para o resolver. A aplicação dos prazos a um ticket continua por confirmar.

![Tempo para posse](capturas/01-sla/087-tempo-para-posse.webp)

<details>
<summary>Ver as 3 capturas desta etapa</summary>

- [87 · Tempo para posse](capturas/01-sla/087-tempo-para-posse.webp)
- [88 · Tempo para resolver](capturas/01-sla/088-tempo-para-resolver.webp)
- [89 · Associação ao nível de serviço](capturas/01-sla/089-associacao-ao-nivel-de-servico.webp)

</details>

### 02 · Estado do servidor Ubuntu

Apache, PHP-FPM e MariaDB estavam ativos. O sistema registou bloqueios temporários de CPU que exigem acompanhamento.

![Serviços, disco e memória](capturas/02-ubuntu/090-servicos-disco-e-memoria.webp)

<details>
<summary>Ver as 5 capturas desta etapa</summary>

- [90 · Serviços, disco e memória](capturas/02-ubuntu/090-servicos-disco-e-memoria.webp)
- [91 · Processos do sistema](capturas/02-ubuntu/091-processos-do-sistema.webp)
- [92 · Fim da listagem de processos](capturas/02-ubuntu/092-fim-da-listagem-de-processos.webp)
- [93 · Sincronização com Chrony](capturas/02-ubuntu/093-sincronizacao-com-chrony.webp)
- [94 · Segunda vista do relógio](capturas/02-ubuntu/094-segunda-vista-do-relogio.webp)

</details>

### 03 · Apache e testes HTTP

A configuração passou no teste de sintaxe. Os dois sites responderam com HTTP 200 no servidor.

![Sintaxe e Virtual Hosts](capturas/03-apache/095-sintaxe-e-virtual-hosts.webp)

<details>
<summary>Ver as 4 capturas desta etapa</summary>

- [95 · Sintaxe e Virtual Hosts](capturas/03-apache/095-sintaxe-e-virtual-hosts.webp)
- [96 · Detalhes dos Virtual Hosts](capturas/03-apache/096-detalhes-dos-virtual-hosts.webp)
- [97 · Resposta do portal BBytes](capturas/03-apache/097-resposta-do-portal-bbytes.webp)
- [98 · Resposta do GLPI](capturas/03-apache/098-resposta-do-glpi.webp)

</details>

### 04 · Diagnóstico e registos

Consultei os alertas do sistema e acompanhei os pedidos do cliente Windows no registo do Apache.

![Alertas de CPU e watchdog](capturas/04-logs/099-alertas-de-cpu-e-watchdog.webp)

<details>
<summary>Ver as 4 capturas desta etapa</summary>

- [99 · Alertas de CPU e watchdog](capturas/04-logs/099-alertas-de-cpu-e-watchdog.webp)
- [100 · Registo de acessos](capturas/04-logs/100-registo-de-acessos.webp)
- [101 · Monitorização em tempo real](capturas/04-logs/101-monitorizacao-em-tempo-real.webp)
- [102 · Pedidos do cliente Windows](capturas/04-logs/102-pedidos-do-cliente-windows.webp)

</details>

### 05 · Utilizadores, permissões e rede

O utilizador www-data conseguiu ler o ponto de entrada e escrever na pasta de dados. A regra HTTP foi registada, mas o UFW continuava inativo.

![Regra HTTP e estado do UFW](capturas/05-acessos/109-regra-http-e-estado-do-ufw.webp)

<details>
<summary>Ver as 6 capturas desta etapa</summary>

- [103 · Contas do laboratório](capturas/05-acessos/103-contas-do-laboratorio.webp)
- [104 · Permissões das pastas](capturas/05-acessos/104-permissoes-das-pastas.webp)
- [105 · Proprietários dos diretórios](capturas/05-acessos/105-proprietarios-dos-diretorios.webp)
- [106 · Teste de escrita em files](capturas/05-acessos/106-teste-de-escrita-em-files.webp)
- [108 · Leitura de index e portas TCP](capturas/05-acessos/108-leitura-de-index-e-portas-tcp.webp)
- [109 · Regra HTTP e estado do UFW](capturas/05-acessos/109-regra-http-e-estado-do-ufw.webp)

</details>

### 06 · Cópias de segurança

Exportei a base de dados. Interrompi a primeira cópia dos ficheiros antes de terminar. O SHA-256 calculado depois da interrupção confirmou apenas que o ficheiro incompleto se manteve inalterado.

![Erro de leitura e verificação SHA-256](capturas/06-backup/116-erro-de-leitura-e-verificacao-sha-256.webp)

<details>
<summary>Ver as 7 capturas desta etapa</summary>

- [110 · Pasta privada de trabalho](capturas/06-backup/110-pasta-privada-de-trabalho.webp)
- [111 · Espaço disponível](capturas/06-backup/111-espaco-disponivel.webp)
- [112 · Dimensão do GLPI](capturas/06-backup/112-dimensao-do-glpi.webp)
- [113 · Exportação MariaDB](capturas/06-backup/113-exportacao-mariadb.webp)
- [114 · Verificação do SQL e início do arquivo](capturas/06-backup/114-verificacao-do-sql-e-inicio-do-arquivo.webp)
- [115 · Interrupção do arquivo](capturas/06-backup/115-interrupcao-do-arquivo.webp)
- [116 · Erro de leitura e verificação SHA-256](capturas/06-backup/116-erro-de-leitura-e-verificacao-sha-256.webp)

</details>

### 07 · Recuperação da base de dados

Importei o SQL numa base de ensaio. A original e a cópia tinham cinco tickets e o ID máximo era 5. A tabela de computadores da cópia tinha oito registos.

![Comparação dos tickets](capturas/07-mariadb/120-comparacao-dos-tickets.webp)

<details>
<summary>Ver as 5 capturas desta etapa</summary>

- [117 · Nome da base de ensaio](capturas/07-mariadb/117-nome-da-base-de-ensaio.webp)
- [118 · Criação da base e importação](capturas/07-mariadb/118-criacao-da-base-e-importacao.webp)
- [119 · Contagem na base original](capturas/07-mariadb/119-contagem-na-base-original.webp)
- [120 · Comparação dos tickets](capturas/07-mariadb/120-comparacao-dos-tickets.webp)
- [121 · Computadores na cópia](capturas/07-mariadb/121-computadores-na-copia.webp)

</details>

### 08 · Recuperação dos ficheiros

O primeiro arquivo terminou com um erro de fim inesperado. Criei uma nova cópia de /var/www/glpi e confirmei a leitura e o SHA-256. Ficaram por validar a comparação da configuração e a cópia dos Virtual Hosts do Apache.

![Novo arquivo legível e SHA-256](capturas/08-recuperacao/127-novo-arquivo-legivel-e-sha-256.webp)

<details>
<summary>Ver as 7 capturas desta etapa</summary>

- [122 · Erros de sintaxe do tar](capturas/08-recuperacao/122-erros-de-sintaxe-do-tar.webp)
- [123 · Extração parcial e avisos de datas](capturas/08-recuperacao/123-extracao-parcial-e-avisos-de-datas.webp)
- [124 · Configuração ausente na extração parcial](capturas/08-recuperacao/124-configuracao-ausente-na-extracao-parcial.webp)
- [125 · Diagnóstico do arquivo e relógio](capturas/08-recuperacao/125-diagnostico-do-arquivo-e-relogio.webp)
- [126 · Confirmação do arquivo incompleto](capturas/08-recuperacao/126-confirmacao-do-arquivo-incompleto.webp)
- [127 · Novo arquivo legível e SHA-256](capturas/08-recuperacao/127-novo-arquivo-legivel-e-sha-256.webp)
- [128 · Erro no caminho de comparação](capturas/08-recuperacao/128-erro-no-caminho-de-comparacao.webp)

</details>

### 09 · Conectividade do cliente Windows

O Windows recebeu quatro respostas ao ping, sem perdas. Os pedidos HTTP aos dois domínios devolveram 200. O comando Test-NetConnection requer PowerShell.

![HTTP 200 nos dois domínios](capturas/09-windows/131-http-200-nos-dois-dominios.webp)

<details>
<summary>Ver as 4 capturas desta etapa</summary>

- [129 · Ping local no Ubuntu](capturas/09-windows/129-ping-local-no-ubuntu.webp)
- [130 · Ping do Windows e teste do portal](capturas/09-windows/130-ping-do-windows-e-teste-do-portal.webp)
- [131 · HTTP 200 nos dois domínios](capturas/09-windows/131-http-200-nos-dois-dominios.webp)
- [132 · Segunda vista dos testes HTTP](capturas/09-windows/132-segunda-vista-dos-testes-http.webp)

</details>
