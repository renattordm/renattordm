<div align="center">

# Renato Moura

### Desenvolvedor full-stack · Recife, PE

**Construo produtos em produção — da interface ao dispositivo em campo.**

SaaS para a área da saúde, telemetria e medição individualizada em
condomínios, aplicativos de leitura para equipes de campo e automações
que tiram trabalho manual da operação.

<p>
  <a href="https://laravel.com"><img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel"></a>
  <a href="https://www.php.net"><img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP"></a>
  <a href="https://vuejs.org"><img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" alt="Vue.js"></a>
  <a href="https://www.typescriptlang.org"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"></a>
  <a href="https://flutter.dev"><img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter"></a>
  <a href="https://dart.dev"><img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart"></a>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin"></a>
  <a href="https://www.postgresql.org"><img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"></a>
</p>

<p>
  <a href="https://github.com/renattordm"><img src="https://img.shields.io/badge/SaaS_Sa%C3%BAde-0E6FB8?style=flat-square" alt="SaaS Saúde"></a>
  <a href="https://github.com/renattordm"><img src="https://img.shields.io/badge/Telemetria_IoT-12B5CB?style=flat-square" alt="Telemetria IoT"></a>
  <a href="https://github.com/renattordm"><img src="https://img.shields.io/badge/Apps_de_Campo-17C79B?style=flat-square" alt="Apps de Campo"></a>
  <a href="https://github.com/renattordm"><img src="https://img.shields.io/badge/Automa%C3%A7%C3%A3o-12303F?style=flat-square" alt="Automação"></a>
</p>


</div>

---

## Em resumo

| Frente | O que construo | Em destaque |
|---|---|---|
| 🩺 **Saúde** | SaaS completo de gestão para clínicas de fisioterapia, web + aplicativo Android sobre a mesma API | **GenFisio** |
| 📡 **Telemetria e medição** | Leitura remota e em campo de medidores de água, gás e energia em condomínios: plataformas web, APIs, apps Android, rádio/RF, Bluetooth e MQTT | **TechLink · Coleta GL · AppLeitura Telemetria** |
| 📊 **Produtividade e gestão** | Painéis de leituras e indicadores, automação com concessionárias e gestão empresarial modular | **PLIP · AutoCont · TechSuite** |

> A maior parte do código é de produtos em produção e de empresas, por isso
> os repositórios são privados. Este portfólio lista apenas projetos que eu
> criei — projetos de outras pessoas, mesmo com a minha contribuição, ficam
> de fora.

---

## 🩺 Saúde — GenFisio

Produto que criei e mantenho em produção para fisioterapeutas e clínicas:
agenda, prontuário eletrônico com anamneses e evoluções, financeiro,
contratos com assinatura digital, relatórios, lembretes e assinatura de
planos com pagamento online. O que é feito no aplicativo aparece no web,
e vice-versa — um único sistema, uma única API.

| Projeto | O que faz | Stack |
|---|---|---|
| **GenFisio** *(web)* | Sistema de gestão multi-clínica: agenda com sincronização Google, prontuário, financeiro, contratos, relatórios e planos | Laravel 12 · Vue 3 · Inertia · PostgreSQL |
| **GenFisio App** *(Android)* | Aplicativo completo com os mesmos módulos do web, usando o mesmo login e a mesma API | Flutter · Dart |

👉 [genfisio.com.br](https://genfisio.com.br)

---

## 📡 Telemetria e medição — Techmetria

Medição individualizada de água, gás e energia em condomínios residenciais
e comerciais. Trabalho em todas as camadas: o medidor que transmite por
rádio, o aplicativo do técnico em campo, as integrações que recebem as leituras e o
painel onde a operação acompanha tudo.

### Plataformas e monitoramento

| Projeto | O que faz | Stack |
|---|---|---|
| **TechLink** | Monitoramento de leituras IoT: condomínios, dispositivos e consumo, com sincronização via API e ingestão em tempo real via MQTT | Laravel · Vue 3 |
| **PLIP** *(nova geração)* | Painel de Leitura e Indicadores de Produtividade: gestão operacional e analítica das medições de água, gás e energia | Laravel · Vue 3 · TypeScript · PostgreSQL |
| **AutoCont** | Automação com concessionárias: monitoramento, sincronização e emissão de segundas vias de água, esgoto e gás para condomínios | Laravel · Vue 3 · Inertia |

### Aplicativos de campo

Ferramentas usadas por técnicos andando pelos condomínios — leitura visual,
coleta por rádio/Bluetooth e configuração de transmissores pelo celular.

| Projeto | O que faz | Stack |
|---|---|---|
| **AppLeitura Telemetria** | Leitura de telemetria de medidores Izar e Cyble | Flutter · Dart |
| **Coleta GL** | Coleta de leituras de medidores Group Link One pelos corredores do condomínio | Kotlin nativo |
| **Piot** | Monitora e configura transmissores de medidores de água pelo celular, via receptor USB/OTG — substitui o programa de desktop em campo | Flutter · Dart |
| **Temetra 2.0** | Leitura de medidores EverBlu Cyble Enhanced | Flutter · Dart |

### Hardware e rádio

| Projeto | O que faz | Stack |
|---|---|---|
| **Antena Cyble** | Firmware de antena portátil para leitura de medidores Itron EverBlu Cyble em 433 MHz | ESP32-C3 · CC1101 · C++ · PlatformIO |

---

## 📊 Produtividade, gestão e automação

| Projeto | O que faz | Stack |
|---|---|---|
| **PLIP** | Painel de Leituras e Indicadores de Produtividade das equipes de medição | Next.js · React · TypeScript · PostgreSQL |
| **TechSuite** | Sistema modular de gestão empresarial: manutenção de veículos e horas extras, preparado para novos módulos | Laravel 12 · Vue 3 · Inertia · PostgreSQL |

---

## 🧰 Stack

| Camada | Tecnologias |
|---|---|
| **Backend** | Laravel · PHP · APIs REST · Sanctum · filas e jobs · Redis |
| **Frontend** | Vue 3 · Inertia · TypeScript · Tailwind CSS |
| **Mobile** | Flutter · Dart · Kotlin nativo (Android) |
| **Dados** | PostgreSQL · MySQL |
| **IoT e campo** | MQTT · Bluetooth/BLE · rádio 433 MHz · ESP32 · USB/OTG |
| **Integrações** | Google Agenda · Asaas · Stripe · WhatsApp · concessionárias |
| **Infra** | Linux · deploy contínuo · testes automatizados |

## Como eu trabalho

- **Produto em produção primeiro** — sistema bom é o que a equipe usa todo
  dia, no escritório e no corredor do condomínio.
- **Ponta a ponta** — do firmware do leitor ao painel de indicadores,
  passando por API, aplicativo e automação.
- **Evolução contínua** — produtos que crescem por etapas, sem parar a
  operação de quem usa todo dia.

---

<div align="center">

**Renato Moura** · Recife, PE

</div>
