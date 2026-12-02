# BruteForce-Lab

Laboratório de cibersegurança para análise de autenticação, identificação de credenciais fracas e documentação de medidas defensivas.

## Objetivo e escopo

Avaliar serviços de autenticação em um ambiente virtual de treinamento com Kali Linux e Metasploitable 2. Os testes foram registrados entre 1 e 2 de dezembro de 2026 (horários exibidos no Kali). O alvo é a máquina de laboratório em endereço IPv4 privado. Não foram realizados testes em sistemas de terceiros neste registro.

**Ferramentas:** Nmap 7.99, Medusa 2.3, Enum4linux e SMBClient.

## Resumo dos resultados

| Serviço | Porta | Resultado observado |
|---|---:|---|
| FTP | 21 | Credencial padrão válida identificada pelo Medusa |
| SSH | 22 | Serviço identificado; autenticação não testada nas evidências |
| HTTP / DVWA | 80 | HTTP 302; teste de autenticação inconclusivo |
| SMB / Samba | 139 e 445 | Enumeração, credencial padrão válida e listagem de compartilhamentos |

## Reconhecimento

O Nmap registrou as cinco portas examinadas como abertas, identificando vsftpd 2.3.4, OpenSSH 4.7p1 Debian 8ubuntu1, Apache httpd 2.2.8 e Samba. A presença de um serviço não comprova, por si só, uma vulnerabilidade explorada.

## Cenários de teste

### Cenário 1 — Autenticação FTP (porta 21)

O Medusa registrou `ACCOUNT FOUND` e `SUCCESS` para uma credencial padrão do laboratório. A evidência comprova o resultado informado pela ferramenta, mas não demonstra transferência de arquivos.

### Cenário 2 — Autenticação HTTP / DVWA (porta 80)

O módulo web-form do Medusa registrou erros HTTP 302 (redirecionamento). Nenhuma credencial válida foi confirmada na captura. O resultado é inconclusivo, e não demonstra sucesso nem ausência de vulnerabilidade.

### 📌 Cenário 3: Enumeração de Usuários e Teste de Credenciais em SMB (Portas 139/445)

1. **Enumeração de Usuários (`enum4linux`):**
   Explorando uma *Null Session* (sessão anônima sem usuário ou senha) no serviço Samba, foi possível listar contas do sistema:
   ```bash
   enum4linux -U 192.168.1.5
   ```
   **Descoberta:** a captura registra contas como `msfadmin`, `service`, `mysql`, `sshd` e `uucp`. A enumeração não comprova que todas as contas estejam habilitadas para autenticação.

2. **Teste de Credenciais (`Medusa`):**
   Com os usuários mapeados, foi realizado um teste de autenticação utilizando o módulo `smbnt` no laboratório:
   ```bash
   medusa -h 192.168.1.5 -U users.txt -P passwords.txt -M smbnt -t 6
   ```
   **Resultado observado:** o Medusa 2.3 registrou uma credencial padrão válida do ambiente de treinamento e indicou `SUCCESS (ADMIN$ - Access Allowed)`.

   O uso de listas de usuários e senhas caracteriza um teste de credenciais por dicionário; password spraying é a tentativa de uma ou poucas senhas contra várias contas.

3. **Validação de Acesso (`smbclient`):**
   ```bash
   smbclient -L //192.168.1.5 -U msfadmin
   ```
   **Resultado observado:** listagem de `print### 📌 Cenário 3: Enumeração de Usuários e Teste de Credenciais em SMB (Portas 139/445)

1. **Enumeração de Usuários (`enum4linux`):**
   Explorando uma *Null Session* (sessão anônima sem usuário ou senha) no serviço Samba, foi possível listar contas do sistema:
   ```bash
   enum4linux -U 192.168.1.5
   ```
   **Descoberta:** a captura registra contas como `msfadmin`, `service`, `mysql`, `sshd` e `uucp`. A enumeração não comprova que todas as contas estejam habilitadas para autenticação.

2. **Teste de Credenciais (`Medusa`):**
   Com os usuários mapeados, foi realizado um teste de autenticação utilizando o módulo `smbnt` no laboratório:
   ```bash
   medusa -h 192.168.1.5 -U users.txt -P passwords.txt -M smbnt -t 6
   ```
   **Resultado observado:** o Medusa 2.3 registrou uma credencial padrão válida do ambiente de treinamento e indicou `SUCCESS (ADMIN$ - Access Allowed)`.

   O uso de listas de usuários e senhas caracteriza um teste de credenciais por dicionário; password spraying é a tentativa de uma ou poucas senhas contra várias contas.

3. **Validação de Acesso (`smbclient`):**
   ```bash
   smbclient -L //192.168.1.5 -U msfadmin
   ```
   , `tmp`, `opt`, `IPC### 📌 Cenário 3: Enumeração de Usuários e Teste de Credenciais em SMB (Portas 139/445)

1. **Enumeração de Usuários (`enum4linux`):**
   Explorando uma *Null Session* (sessão anônima sem usuário ou senha) no serviço Samba, foi possível listar contas do sistema:
   ```bash
   enum4linux -U 192.168.1.5
   ```
   **Descoberta:** a captura registra contas como `msfadmin`, `service`, `mysql`, `sshd` e `uucp`. A enumeração não comprova que todas as contas estejam habilitadas para autenticação.

2. **Teste de Credenciais (`Medusa`):**
   Com os usuários mapeados, foi realizado um teste de autenticação utilizando o módulo `smbnt` no laboratório:
   ```bash
   medusa -h 192.168.1.5 -U users.txt -P passwords.txt -M smbnt -t 6
   ```
   **Resultado observado:** o Medusa 2.3 registrou uma credencial padrão válida do ambiente de treinamento e indicou `SUCCESS (ADMIN$ - Access Allowed)`.

   O uso de listas de usuários e senhas caracteriza um teste de credenciais por dicionário; password spraying é a tentativa de uma ou poucas senhas contra várias contas.

3. **Validação de Acesso (`smbclient`):**
   ```bash
   smbclient -L //192.168.1.5 -U msfadmin
   ```
   , `ADMIN### 📌 Cenário 3: Enumeração de Usuários e Teste de Credenciais em SMB (Portas 139/445)

1. **Enumeração de Usuários (`enum4linux`):**
   Explorando uma *Null Session* (sessão anônima sem usuário ou senha) no serviço Samba, foi possível listar contas do sistema:
   ```bash
   enum4linux -U 192.168.1.5
   ```
   **Descoberta:** a captura registra contas como `msfadmin`, `service`, `mysql`, `sshd` e `uucp`. A enumeração não comprova que todas as contas estejam habilitadas para autenticação.

2. **Teste de Credenciais (`Medusa`):**
   Com os usuários mapeados, foi realizado um teste de autenticação utilizando o módulo `smbnt` no laboratório:
   ```bash
   medusa -h 192.168.1.5 -U users.txt -P passwords.txt -M smbnt -t 6
   ```
   **Resultado observado:** o Medusa 2.3 registrou uma credencial padrão válida do ambiente de treinamento e indicou `SUCCESS (ADMIN$ - Access Allowed)`.

   O uso de listas de usuários e senhas caracteriza um teste de credenciais por dicionário; password spraying é a tentativa de uma ou poucas senhas contra várias contas.

3. **Validação de Acesso (`smbclient`):**
   ```bash
   smbclient -L //192.168.1.5 -U msfadmin
   ```
    e `msfadmin`, identificação de `Samba 3.0.20-Debian` e reconexão SMB1 para listar o grupo de trabalho. A listagem, isoladamente, não comprova acesso de leitura ou escrita nem privilégios administrativos.


## Mitigações

| Risco | Mitigação |
|---|---|
| Enumeração anônima | Restringir sessões anônimas (`restrict anonymous = 2` no `smb.conf`, quando compatível com a versão e os requisitos do serviço). |
| Protocolo legado | Desativar SMBv1 e atualizar o Samba. |
| Credenciais fracas ou padrão | Substituir senhas padrão e utilizar senhas fortes e únicas. |
| Tentativas repetidas de autenticação | Monitorar falhas de login e aplicar políticas de limitação ou bloqueio adequadas. |
| Exposição de compartilhamentos | Aplicar menor privilégio e restringir o acesso à rede. |
| FTP sem criptografia | Substituir FTP por SFTP ou outro transporte seguro. |
| Autenticação web | Proteger sessões, aplicar limitação de tentativas e monitorar falhas de autenticação. |


## 📸 Evidências e capturas de tela

Capturas originais do laboratório, organizadas cronologicamente na pasta [images/](images/).

### 00 — Preparação do laboratório

Estrutura de diretórios e listas de teste com credenciais demonstrativas.

![Preparação do laboratório](images/00-preparacao.png)

### 01 — Reconhecimento de serviços

Nmap: identificação de cinco portas abertas e versões dos serviços.

![Reconhecimento com Nmap](images/01-reconhecimento-nmap.png)

### 02 — Teste de autenticação FTP

Medusa: resultado positivo para uma credencial padrão do laboratório.

![Teste FTP](images/02-ftp-medusa.png)

### 03 — Teste de autenticação HTTP

Medusa: respostas HTTP 302; resultado inconclusivo.

![Teste HTTP](images/03-http-medusa.png)

### 04 — Enumeração SMB

Enum4linux: listagem de contas e identificadores RID.

![Enumeração SMB](images/04-enumeracao-smb.png)

### 05 — Teste de autenticação SMB

Medusa: resultado positivo reportado pelo módulo SMB.

![Teste SMB](images/05-autenticacao-smb.png)

### 06 — Validação dos compartilhamentos

SMBClient: listagem dos compartilhamentos e versão do Samba.

![Listagem SMB](images/06-validacao-smb.png)

## Conclusão

As evidências mostram o risco de credenciais padrão e da exposição de serviços legados. O laboratório também demonstra a importância de distinguir um resultado positivo de uma resposta inconclusiva e de separar listagem de recursos de comprovação de privilégios. As medidas de mitigação apresentadas são recomendações; sua aplicação e eficácia não foram verificadas neste conjunto de capturas.

> Material educacional para ambientes próprios ou expressamente autorizados. As capturas exibem credenciais demonstrativas do laboratório vulnerável.

## Créditos e origem do desafio

Este laboratório foi desenvolvido como resolução de um desafio prático proposto pela [DIO — Digital Innovation One](https://www.dio.me/), durante a aula ministrada por **Isadora Ferrão**. Os testes, as capturas de tela e a documentação deste repositório correspondem à prática realizada pelo autor do projeto.

Agradecimentos à instrutora e à DIO pela proposta de aprendizado em cibersegurança.

- [Isadora Ferrão — LinkedIn](https://www.linkedin.com/in/isadora-ferrao/)
- [Isadora Ferrão — GitHub](https://github.com/IsadoraFerrao)
