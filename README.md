# 🛡️ Desafio DIO: Ataque de Brute Force de Senhas com Medusa e Kali Linux

Repositório desenvolvido para documentar e comprovar a conclusão do desafio prático do bootcamp **Santander - Cibersegurança do Zero à Prática**, promovido pela [DIO](https://www.dio.me/).

> **⚠️ Aviso Legal / Disclaimer:** Todo o conteúdo, comandos e técnicas documentados neste repositório têm fins **exclusivamente educacionais**. Os testes foram realizados em um ambiente de laboratório controlado e isolado. O uso dessas ferramentas contra sistemas sem autorização prévia e expressa é ilegal.

---

## 🎯 Objetivo

Demonstrar na prática como funciona um ataque de força bruta (brute force) contra serviços de autenticação (como FTP, SSH ou formulários web) utilizando a ferramenta **Medusa** no **Kali Linux**, compreendendo os riscos de credenciais fracas e as principais formas de mitigação.

---

## 🛠️ Ferramentas e Ambiente

* **Máquina Atacante:** Kali Linux
* **Máquina Alvo (Lab):** Metasploitable 2 *(ou substitua pelo ambiente utilizado)*
* **Ferramenta Principal:** [Medusa](https://github.com/jmk-foofus/medusa) (paralelizador de ataques de força bruta)
* **Wordlists:** `senhas_spray.txt`,`pass.txt`  ou listas customizadas de usuários e senhas

---

## 🚀 Metodologia / Passo a Passo

### 1. Preparação das Wordlists
Criação ou seleção dos arquivos contendo possíveis nomes de usuário (`smb_users.txt`) e senhas (`senhas_spray.txt`) para o ataque.

### 2. Identificação do Alvo
Verificação da conectividade e das portas/serviços abertos na máquina alvo (ex.: `nmap <IP_DO_ALVO>`).

### 3. Execução do Ataque com Medusa
Exemplo de comando utilizado contra o serviço **FTP** (ou **SSH**, ajuste o parâmetro `-M` conforme o seu teste):

```bash
medusa -h <IP_DO_ALVO> -U users.txt -P passwords.txt -M ftp
