# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

> **Aviso Legal:** Este projeto foi desenvolvido exclusivamente para fins educacionais em um ambiente de laboratório isolado e controlado (rede Host-Only). Nenhum teste foi realizado em sistemas de terceiros ou sem autorização prévia.

## 📌 Sobre o Projeto
Este projeto documenta a simulação prática de ataques de força bruta (*brute force*) e *password spraying* utilizando **Kali Linux** e a ferramenta **Medusa** contra o ambiente intencionalmente vulnerável **Metasploitable 2** (incluindo a aplicação web **DVWA**). Além da execução dos testes, são apresentadas medidas de mitigação e boas práticas de defesa.

## 🛠️ Ambiente e Ferramentas Utilizadas
- **Hipervisor:** Oracle VM VirtualBox
- **Configuração de Rede:** Rede Exclusiva de Anfitrião (*Host-Only Adapter*) — laboratório isolado da internet
- **Máquina Atacante:** Kali Linux (`192.168.56.102`)
- **Máquina Alvo:** Metasploitable 2 (`192.168.56.101`)
- **Ferramentas:** `Nmap`, `Medusa` e `Enum4linux`

---

## 🔍 1. Reconhecimento do Alvo
Com as duas máquinas virtuais iniciadas na mesma rede interna, foi realizada a descoberta do host ativo e o mapeamento das portas e serviços abertos no Metasploitable 2:

```bash
nmap -sn 192.168.56.0/24
nmap -sV 192.168.56.101
