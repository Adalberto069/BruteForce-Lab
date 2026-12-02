# BruteForce-Lab
Cybersecurity laboratory for studying authentication, password security and penetration testing.

## Objetivo

Documentar testes de autenticação SMB em um ambiente virtual controlado, utilizando Kali Linux e Metasploitable 2. Os testes são restritos a máquinas próprias ou expressamente autorizadas.

### 📌 Cenário 3: Enumeração de Usuários e Teste de Credenciais em SMB (Portas 139/445)

1. **Enumeração de Usuários (`enum4linux`):**
   Explorando uma *Null Session* (sessão anônima sem usuário ou senha) no serviço Samba, foi possível listar contas do sistema:
   ```bash
   enum4linux -U 192.168.1.5
   ```
   **Descoberta relatada:** `msfadmin`, `user`, `service`, `postgres` e `root`. A enumeração não comprova que todas as contas estejam habilitadas para autenticação.

2. **Teste de Credenciais (`Medusa`):**
   Com os usuários mapeados, foi realizado um teste de autenticação utilizando o módulo `smbnt` no laboratório:
   ```bash
   medusa -h 192.168.1.5 -U users.txt -P passwords.txt -M smbnt -t 6
   ```
   **Resultado relatado:** `msfadmin:msfadmin [SUCCESS (ADMIN$ - Access Allowed)]`.

   O uso de listas de usuários e senhas caracteriza um teste de credenciais por dicionário; password spraying é a tentativa de uma ou poucas senhas contra várias contas.

3. **Validação de Acesso (`smbclient`):**
   ```bash
   smbclient -L //192.168.1.5 -U msfadmin
   ```
   **Resultado relatado:** listagem dos compartilhamentos `tmp`, `opt`, `ADMIN$` e `msfadmin` e identificação da versão legada `Samba 3.0.20-Debian` (SMBv1). A listagem, isoladamente, não comprova acesso de leitura ou escrita nem privilégios administrativos.

## Mitigações

| Risco | Mitigação |
|---|---|
| Enumeração anônima | Restringir sessões anônimas (`restrict anonymous = 2` no `smb.conf`, quando compatível com a versão e os requisitos do serviço). |
| Protocolo legado | Desativar SMBv1 e atualizar o Samba. |
| Credenciais fracas ou padrão | Substituir senhas padrão e utilizar senhas fortes e únicas. |
| Tentativas repetidas de autenticação | Monitorar falhas de login e aplicar políticas de limitação ou bloqueio adequadas. |
| Exposição de compartilhamentos | Aplicar menor privilégio e restringir o acesso à rede. |

## 📸 Evidências e capturas de tela

Capturas do ambiente virtual e dos resultados do laboratório. As imagens serão armazenadas na pasta [`images/`](images/).

### 00 — Preparação do laboratório

Criação da estrutura de pastas e listas de teste no Kali Linux.

![Preparação do laboratório](images/00-preparacao.png)

### 01 — Ambiente de testes

*Pendente de captura:* Kali Linux e Metasploitable 2.
<!-- ![Ambiente de testes](images/01-ambiente.png) -->

### 02 — Enumeração SMB

*Pendente de captura:* evidência da enumeração no laboratório.
<!-- ![Enumeração SMB](images/02-enumeracao-smb.png) -->

### 03 — Teste de autenticação

*Pendente de captura:* resultado do teste de autenticação.
<!-- ![Teste de autenticação](images/03-autenticacao.png) -->

### 04 — Validação dos compartilhamentos

*Pendente de captura:* resultado da validação SMB.
<!-- ![Validação SMB](images/04-validacao-smb.png) -->

> Os resultados foram relatados pelo autor. A captura de preparação foi publicada; as demais estão pendentes. Antes do envio, ocultar informações pessoais, tokens e credenciais que não sejam exclusivamente de demonstração.
