<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=230&section=header&text=Moto%20G7%20Server&fontSize=66&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Um%20celular%20aposentado%20que%20virou%20infraestrutura&descAlignY=58&descSize=20" alt="Moto G7 Server" width="100%" />

### ♻️ Hardware reaproveitado · 🔒 rede privada · 🤖 automação · 📊 observabilidade

**Um Moto G7 que iria para a gaveta virou servidor pessoal ligado 24 horas:**
automação de vídeos, administração remota segura e monitoramento —
sem nuvem paga, com consumo mínimo e engenharia de verdade.

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=19&pause=900&color=2EC4B6&center=true&vCenter=true&width=720&lines=Celular+aposentado+%E2%86%92+servidor+24%2F7;Automa%C3%A7%C3%A3o+de+v%C3%ADdeos+de+ponta+a+ponta;Administra%C3%A7%C3%A3o+remota+s%C3%B3+por+rede+privada;Observabilidade+antes+de+achismo" alt="Destaques do projeto" />

![Status](https://img.shields.io/badge/STATUS-EM%20OPERA%C3%87%C3%83O-2ea44f?style=flat-square)
![Hardware](https://img.shields.io/badge/HARDWARE-MOTO%20G7%20REAPROVEITADO-0e75b6?style=flat-square)
![Consumo](https://img.shields.io/badge/CONSUMO-BAIX%C3%8DSSIMO-2ec4b6?style=flat-square)
![Nuvem paga](https://img.shields.io/badge/NUVEM%20PAGA-NENHUMA-6f42c1?style=flat-square)
![Acesso](https://img.shields.io/badge/ACESSO-S%C3%93%20REDE%20PRIVADA-d73a49?style=flat-square)
![Idioma](https://img.shields.io/badge/IDIOMA-PORTUGU%C3%8AS-2ea44f?style=flat-square)
![Vitrine](https://img.shields.io/badge/REPOSIT%C3%93RIO-VITRINE%20P%C3%9ABLICA-f9c513?style=flat-square&labelColor=555)
![Núcleo](https://img.shields.io/badge/N%C3%9ACLEO-PRIVADO-24292f?style=flat-square)
![Direitos](https://img.shields.io/badge/DIREITOS-RESERVADOS-24292f?style=flat-square)

[**A ideia**](#-a-ideia) · [**Arquitetura**](#%EF%B8%8F-arquitetura) · [**O que ele faz**](#-o-que-ele-faz) · [**Stack**](#-stack) · [**Segurança**](#-seguran%C3%A7a-por-desenho) · [**Autor**](#-autor)

</div>

---

## 💡 A ideia

Todo mundo tem um celular antigo esquecido numa gaveta. Este projeto prova que ele pode ser **infraestrutura de verdade**: um servidor pessoal enxuto, silencioso e de consumo mínimo, rodando serviços contínuos sem depender de nuvem paga.

> **Engenharia não é comprar máquina maior. É extrair o máximo do que já existe — com segurança, observabilidade e organização.**

O Moto G7 Server é o laboratório vivo dessa ideia: ele orquestra uma pipeline distribuída de automação de vídeos, é administrado remotamente apenas por rede privada e expõe seu estado num painel de monitoramento somente leitura. Quem controla, quem executa e quem observa são papéis separados — como numa arquitetura profissional, só que cabendo no bolso.

## ✨ Por que ele brilha

| ♻️ Sustentabilidade | 🔒 Segurança | 🤖 Automação | 📊 Observabilidade |
|---|---|---|---|
| Celular aposentado como servidor | Acesso só por rede privada | Pipeline de vídeos de ponta a ponta | Painel de status somente leitura |
| Consumo mínimo, ligado 24/7 | SSH somente por chave | Fila de produção organizada | Estado separado do histórico |
| Zero nuvem paga | Nada exposto à internet pública | Pesquisa, geração e monitoramento | Resets explícitos e auditáveis |
| Vida nova ao hardware | Vitrine pública, núcleo privado | Controle ≠ execução | Decisões com evidência, sem achismo |

## 🏗️ Arquitetura

```mermaid
flowchart LR
    A["👤 Operador"] -->|"rede privada"| B["🎛️ Controle e monitoramento"]
    B -->|"comandos e estado"| C["📱 Moto G7 Server"]
    C --> D["🔎 Pesquisa"]
    C --> E["🎬 Fila de produção"]
    C --> F["🎞️ Geração de vídeos"]
    C --> G["📊 Painel somente leitura"]
    G -.->|"status e histórico"| B
```

| Camada | Responsabilidade |
|---|---|
| 🎛️ **Controle** | Administra, agenda e monitora — não executa o trabalho pesado |
| 📱 **Servidor (Moto G7)** | Executa os serviços contínuos com consumo mínimo |
| 🎬 **Pipeline** | Pesquisa → fila de produção → geração → monitoramento |
| 📊 **Observabilidade** | Estado atual e histórico separados, leitura sem efeito colateral |
| 🔒 **Rede** | Tudo trafega por rede privada; nada é exposto publicamente |

## 🚀 O que ele faz

- **🎬 Automação de vídeos** — pipeline distribuída que pesquisa temas, organiza a fila de produção, gera os vídeos e acompanha cada etapa.
- **🛰️ Administração remota segura** — operação completa à distância, somente por rede privada e autenticação por chave.
- **📊 Monitoramento contínuo** — painel somente leitura com o estado do sistema, sem risco de alterar nada ao consultar.
- **🧾 Histórico auditável** — estado persistente separado do registro histórico; resets são explícitos, nunca silenciosos.
- **🧩 Separação de responsabilidades** — quem controla e monitora é diferente de quem executa, facilitando manutenção e evolução.
- **🌱 Operação enxuta** — hardware reaproveitado, baixo consumo e nenhum custo de nuvem para manter o serviço no ar.

## 🛠️ Stack

<div align="center">

![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Termux](https://img.shields.io/badge/Termux-000000?style=for-the-badge&logo=gnubash&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![SSH](https://img.shields.io/badge/SSH%20por%20chave-231F20?style=for-the-badge&logo=gnubash&logoColor=white)
![Rede privada](https://img.shields.io/badge/Rede%20privada%20mesh-24292f?style=for-the-badge&logo=wireguard&logoColor=white)

</div>

## 🔒 Segurança por desenho

- **Nada exposto:** o servidor não é acessível pela internet pública — só por rede privada.
- **Autenticação por chave:** sem senhas trafegando, sem atalhos.
- **Vitrine limpa:** este repositório é só apresentação. Nenhum código operacional, endereço, usuário, caminho ou credencial aparece aqui.
- **Núcleo privado:** código de administração, scripts e operação do dia a dia vivem em repositório privado, no mesmo modelo dos demais projetos do autor — como o [Pergunta aí](https://github.com/Vagnerkrg/pergunta-ai), cuja vitrine é pública e o núcleo, protegido.
- **Leitura sem risco:** consultar o estado nunca altera o sistema.

## 🧭 Princípios do projeto

| Princípio | Na prática |
|---|---|
| ♻️ **Reaproveitar antes de comprar** | Hardware esquecido vira infraestrutura útil |
| 🔒 **Segurança primeiro** | Rede privada, chave, núcleo fechado |
| 📊 **Observar antes de mexer** | Estado e histórico sempre visíveis |
| 🧩 **Separar responsabilidades** | Controle, execução e leitura em papéis distintos |
| 🧾 **Tudo auditável** | Resets explícitos, decisões registradas |
| 🌱 **Enxuto por padrão** | Baixo consumo, zero nuvem paga, manutenção simples |

## 👤 Autor

<div align="center">

**Vagner Ferreira**

Cientista de Dados · Engenheiro de IA · criador do [Pergunta aí](https://github.com/Vagnerkrg/pergunta-ai)

[![GitHub](https://img.shields.io/badge/GitHub-Vagnerkrg-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Vagnerkrg)
[![Pergunta aí](https://img.shields.io/badge/Pergunta%20a%C3%AD-vitrine%20p%C3%BAblica-0e75b6?style=for-the-badge)](https://github.com/Vagnerkrg/pergunta-ai)

</div>

## ⚖️ Direitos autorais e uso

Copyright © 2026 Vagner Ferreira. Todos os direitos reservados.

Este repositório é uma **vitrine pública de apresentação**. A visualização não concede licença de cópia, modificação, distribuição, clonagem ou exploração comercial do projeto, do código (mantido em repositório privado), da documentação ou da identidade visual. Veja [`LICENSE`](LICENSE) e [`NOTICE`](NOTICE).

<div align="center">

### 📱 Um celular aposentado. Um servidor de verdade. ♻️

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,50:203A43,100:0F2027&height=120&section=footer" alt="Rodapé" width="100%" />

</div>
