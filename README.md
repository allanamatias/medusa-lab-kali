README

# Laboratório Prático com Kali Linux, Medusa, Metasploitable 2 e DVWA

## Descrição

Este projeto foi desenvolvido com foco educacional para simular cenários controlados de auditoria de segurança utilizando Kali Linux, Metasploitable 2, DVWA e Medusa.

O objetivo principal foi compreender técnicas de validação de credenciais fracas, reconhecimento de serviços expostos e análise de vulnerabilidades comuns em ambientes inseguros.

> Todos os testes foram realizados em laboratório isolado e autorizado.

---

# Índice

1. Ambiente Utilizado
2. Configuração das Máquinas Virtuais
3. Reconhecimento Inicial
4. Teste de Autenticação FTP
5. Aplicação Web DVWA
6. Mitigações Recomendadas
7. Conclusão

---

# 1. Ambiente Utilizado

| Recurso           | Utilização                |
| ----------------- | ------------------------- |
| Oracle VirtualBox | Virtualização             |
| Kali Linux        | Máquina de testes         |
| Metasploitable 2  | Máquina vulnerável        |
| DVWA              | Aplicação web vulnerável  |
| Medusa            | Auditoria de autenticação |
| Nmap              | Enumeração de serviços    |

---

# 2. Configuração das Máquinas Virtuais

## Máquinas criadas no VirtualBox

![VMs](images/01-vms.png)

## Máquinas em execução

![VMs Running](images/02-vms-running.png)

## Snapshot inicial do Metasploitable

Foi criado snapshot para restauração rápida do ambiente após testes.

![Snapshot](images/03-initialconfig-meta.png)

## Identificação do IP da máquina alvo

![IP Metasploitable](images/04-ip-meta.png)

---

# 3. Reconhecimento Inicial

## Teste de conectividade

Foi validada comunicação entre as VMs.

![Ping](images/05-ping.png)

## Scan de portas e serviços

Foi realizado reconhecimento inicial para identificar serviços expostos.

![Nmap](images/06-nmap.png)

### Serviços identificados:

* FTP
* HTTP
* SMB
* SSH
* Banco de dados

Entre outros... 
---

# 4. Teste de Autenticação FTP

## Criação de wordlists simples

Foram criadas listas básicas de usuários e senhas para validação controlada.

![Wordlists](images/07-wordlists.png)

## Auditoria com Medusa

Durante os testes, foram identificadas credenciais fracas válidas no serviço FTP.

![Medusa Success](images/08-medusa-success.png)

## Validação de acesso FTP

Após a descoberta, foi realizado login controlado para confirmação.

![FTP Login](images/09-ftp-login.png)

### Análise

A existência de credenciais simples demonstra fragilidade em políticas de senha.

---

# 5. Aplicação Web DVWA

## Acesso à aplicação vulnerável

Foi realizado acesso via navegador da VM Kali Linux.

![DVWA](images/10-dvwa.png)

## Configuração de segurança

Nível ajustado para **Low**, permitindo fins educacionais.

![Security Low](images/11-dvwa-security-low.png)

## Módulo Brute Force

Foi analisado o módulo de autenticação vulnerável para compreender ausência de controles contra tentativas repetidas.

![Brute Force Module](images/12-dvwa-bruteforce-module.png)

# 6. Mitigações Recomendadas

## FTP

* Desativar FTP legado
* Utilizar SFTP
* MFA quando aplicável
* Senhas fortes

## Aplicações Web

* CAPTCHA
* Rate limiting
* MFA
* Bloqueio progressivo

## SMB / Rede Interna

* Desativar SMBv1
* Restringir acessos internos
* Monitorar logs
* Política forte de credenciais

---

# 7. Conclusão

O laboratório permitiu compreender, de forma prática, como serviços inseguros e senhas fracas podem comprometer rapidamente um ambiente.

Também reforçou a importância de:

* hardening de serviços
* políticas de senha robustas
* autenticação multifator
* monitoramento contínuo
* segmentação de rede

Este projeto contribuiu para evolução prática em fundamentos de segurança ofensiva e defensiva.
