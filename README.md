# BruteForce-Lab

Este projeto faz parte de um desafio da [DIO](https://www.dio.me/), proposto durante a aula da instrutora [Isadora Ferrão](https://www.linkedin.com/in/isadora-ferrao/).

A ideia do desafio foi estudar ataques de força bruta e entender, na prática, os riscos de utilizar senhas fracas em diferentes serviços.

## Ambiente do laboratório

- Kali Linux
- Metasploitable 2
- VirtualBox
- Nmap, Medusa, Enum4linux e SMBClient

Todos os testes foram realizados em um ambiente virtual de laboratório.

## Preparação

Comecei organizando os diretórios do projeto e criando duas listas de teste: uma de usuários e outra de senhas.

![Preparação do laboratório](images/00-preparacao.png)

## Reconhecimento com Nmap

Antes dos testes, utilizei o Nmap para identificar as portas abertas e as versões dos serviços disponíveis na máquina.

![Reconhecimento com Nmap](images/01-reconhecimento-nmap.png)

## Cenário 1 — FTP (porta 21)

Utilizei o Medusa para testar a autenticação no serviço FTP. A ferramenta encontrou uma credencial padrão válida, mostrando o risco de manter senhas de fábrica.

![Teste FTP](images/02-ftp-medusa.png)

## Cenário 2 — HTTP / DVWA (porta 80)

No formulário de login do DVWA, o Medusa recebeu respostas HTTP 302 (redirecionamento). Não consegui confirmar uma credencial válida nesse teste, então o resultado ficou inconclusivo.

![Teste HTTP](images/03-http-medusa.png)

## Cenário 3 — SMB (portas 139 e 445)

### Enumeração de usuários

Utilizei o Enum4linux para identificar contas disponíveis no Samba. Entre os usuários encontrados estavam `msfadmin`, `service`, `mysql` e `uucp`.

![Enumeração SMB](images/04-enumeracao-smb.png)

### Teste de autenticação

O Medusa encontrou uma credencial padrão válida e retornou o status SUCCESS para o serviço SMB. O teste utilizou listas de usuários e senhas do laboratório.

![Teste de autenticação SMB](images/05-autenticacao-smb.png)

### Validação com SMBClient

Por último, utilizei o SMBClient para listar os compartilhamentos disponíveis e identifiquei a versão Samba 3.0.20-Debian. A listagem não comprova permissões de leitura, escrita ou administração.

![Validação dos compartilhamentos](images/06-validacao-smb.png)

## Resultados

| Serviço | Resultado |
|---|---|
| FTP | Credencial válida encontrada |
| HTTP / DVWA | Inconclusivo — HTTP 302 |
| SMB | Credencial válida e compartilhamentos listados |

## Como prevenir

- Alterar as senhas padrão e utilizar senhas fortes.
- Limitar tentativas de autenticação e monitorar falhas de login.
- Restringir sessões anônimas no Samba, conforme a configuração do servidor.
- Desativar o SMBv1 e manter os serviços atualizados.
- Restringir o acesso aos compartilhamentos.
- Substituir o FTP por uma alternativa com criptografia.

## Conclusão

Com esse desafio, pude observar como senhas fracas e serviços antigos podem comprometer a segurança de um sistema. Também consegui entender melhor a diferença entre encontrar uma credencial, enumerar usuários e validar o acesso a um serviço.

## Créditos

Desafio proposto pela DIO durante a aula de Isadora Ferrão. Agradeço à instrutora pelo conteúdo e pela oportunidade de colocar os conhecimentos em prática.

- [DIO](https://www.dio.me/)
- [LinkedIn da Isadora Ferrão](https://www.linkedin.com/in/isadora-ferrao/)
- [GitHub da Isadora Ferrão](https://github.com/IsadoraFerrao)

As capturas são dos meus testes em um ambiente de treinamento.
