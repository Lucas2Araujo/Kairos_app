# ⏳ Kairós — Tempo de Qualidade com Deus

<div align="center">

[![Acessar Web App](https://img.shields.io/badge/Acessar_Web_App-GitHub_Pages-02569B?style=for-the-badge&logo=googlechrome&logoColor=white)](https://lucas2araujo.github.io/Kairos_app/)
[![Todas as Releases](https://img.shields.io/badge/Download_APK-Releases-2ea44f?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Lucas2Araujo/Kairos_app/releases/latest)

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)
[![Multiplatform](https://img.shields.io/badge/Platform-Android%20%7C%20Web-4CAF50?style=for-the-badge&logo=android&logoColor=white)](https://flutter.dev/multi-platform)
[![SQLite FTS5](https://img.shields.io/badge/SQLite-FTS5%20Inside-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)

> **Kairós** (*Tempo com Deus*): Hub devocional cristão multiplataforma (Android & Web) moderno, ágil e offline-first. Desenvolvido em **Flutter** nativo para transformar momentos diários em experiências espirituais profundas, unindo **Bíblia Sagrada multiversão**, **Espírito de Profecia (EGW)**, **Planos de Leitura**, **Escola Sabatina interativa**, **Meditações Diárias**, **Hinários Adventistas (Novo e Tradicional)**, **Turmas e Classes** e **Gamificação** com sincronização híbrida na nuvem.

</div>

---

### 📲 Como Acessar e Baixar

- **Versão Web / PWA:** Acesse diretamente pelo navegador em **[lucas2araujo.github.io/Kairos_app](https://lucas2araujo.github.io/Kairos_app/)** (compatível com instalação como PWA).
- **Android (APK):** Baixe a versão mais recente na aba **[Releases](https://github.com/Lucas2Araujo/Kairos_app/releases/latest)**:
  - **ARM64 / ARMv8 (Dispositivos modernos 64-bit):** `Kairos_<versão>_arm64.apk`
  - **ARMv7 / armeabi-v7a (Dispositivos 32-bit):** `Kairos_<versão>_armv7.apk`

---

## 📌 Sumário
- [Visão Geral](#-visão-geral)
- [Stack Tecnológica](#-stack-tecnológica)
- [Principais Funcionalidades](#-principais-funcionalidades)
- [Manual do Usuário e Guia de Instalação](#-manual-do-usuário-e-guia-de-instalação)
- [Contexto Acadêmico e Direitos Autorais](#-contexto-acadêmico-e-direitos-autorais)

---

## 🚀 Visão Geral

O **Kairós** foi construído em **Flutter/Dart** nativo para oferecer renderização fluida a 60/120 FPS, compatibilidade Android/Web a partir de uma única base de código e consumo reduzido de memória.

A aplicação opera com filosofia **offline-first** e suporte a sincronização híbrida opcional na nuvem, integrando **Busca Full-Text (FTS5)** insensível a acentuação, múltiplas bases relacionais SQLite, cálculo astronômico solar em tempo real (algoritmo NOAA) para a recepção do Sábado e um motor visual versátil com **11 estilos de tema**.

---

## 🛠️ Stack Tecnológica

| Camada | Tecnologia | Descrição |
| :--- | :--- | :--- |
| **Framework** | Flutter 3.x (Canal Estável) | UI compilada nativamente para ARM/x86 e Web |
| **Linguagem** | Dart 3.x | Sound null-safety, suporte multiplataforma e concorrência assíncrona |
| **Banco de Dados** | SQLite (FTS5 + Wasm na Web) | Armazenamento local offline-first com índices virtuais de busca rápida |
| **Design System** | Material 3 + `ThemeEngine` (11 estilos) | *Material You*, *Liquid Glass*, *Apple Glass*, *Real Glass*, *Pergaminho Clássico/Editorial*, *Aurora*, *OLED Vivo*, *Zen*, *Retrô ICS Holo* e *Windows 95* |
| **Cálculo Solar** | Algoritmo NOAA | Cálculo astronômico autônomo offline de pôr do sol e lembretes para o Sábado |
| **Nuvem & Mídia** | Supabase Auth/REST + Cloudflare R2 | Autenticação Google OAuth / E-mail, merge híbrido de progresso e streaming/download de áudios |

---

## ✨ Principais Funcionalidades

### 1. 🏠 Dashboard & Home Dinâmica
- **Header de Boas-Vindas:** Saudação temporal com subtítulos devocionais e indicadores de ofensiva/gotas.
- **Barra de Busca Global:** Pesquisa simultânea em Bíblia, Hinários, Meditações e Lições.
- **Banner Dinâmico do Versículo & Pôr do Sol:** Versículo do dia com exportação de imagem para redes sociais e transição automática às sextas-feiras com contagem regressiva para o pôr do sol.
- **Grade de Módulos:** Acesso rápido à Bíblia Sagrada, Planos de Leitura, Hinários, Escola Sabatina, Encontre uma Igreja, Turmas/Classes, Quizzes e Espírito de Profecia.

### 2. 📖 Bíblia Sagrada Offline, Perícopes e Comentários
- Base bíblica multiversão offline com download sob demanda (`ARA`, `NVI`, `NTLH`, `KJA`, `AS21` e `AVM`).
- Modos de leitura: **Versículo por Versículo**, **Texto Corrido contínuo** e **Livro Imersivo**.
- Painel de estudo com perícopes literárias, referências cruzadas e comentários multi-autor (*Matthew Henry PT-BR*, *Notas EGW / Comentário Adventista*, *Jamieson-Fausset-Brown*).
- Comparador paralelo entre traduções e marca-texto colorido sincronizado.

### 3. 📚 Espírito de Profecia (EGW) & Planos de Leitura
- Catálogo completo (~79 obras em português) com download offline e sistema dual de capas (clássicas e estilo minimalista Nova CPB).
- Referências bíblicas inline clicáveis dentro dos parágrafos.
- Planos de leitura com missões em 2 etapas (Leitura Bíblica + Capítulo do Espírito de Profecia).

### 4. 🧠 Escola Sabatina Interativa & Luz Menor
- Lições trimestrais para Adultos e Jovens com download offline, marcadores de parágrafo, anotações, respostas, resumos *Luz Menor*, tirinhas, mapa mental e quizzes.

### 5. 🌅 Meditações Diárias & Pôr do Sol (NOAA)
- Quatro categorias integradas: **Jovens**, **Adultos**, **Mulher** e **Pôr do Sol**, com cache offline e cálculo astronômico autônomo via algoritmo NOAA.

### 6. 🎵 Hinários Adventistas, Comparador & Agente de Cultos
- Consulta e pesquisa FTS5 no **Hinário Novo (2022 — 601 hinos)** e **Hinário Antigo (1996 — 613 hinos)** com player de áudio (streaming ou cache offline).
- Comparador Novo $\times$ Antigo (**873 pares** indexados) e **Agente Organizador de Cultos** para montagem de sequências litúrgicas em 5 momentos.

### 7. 🪔 Gamificação & Sincronização Híbrida na Nuvem
- Inspirado na **Parábola das Dez Virgens** (Mateus 25): ofensiva diária/mensal, Gotas de Azeite (XP), troféus, avatar customizável e rastreador de foco Anti-AFK.
- Sincronização híbrida offline-first entre múltiplos dispositivos sem sobrescrever progresso local.

### 8. 👥 Turmas, Classes & Pequenos Grupos
- Gestão completa para professores e alunos, código de convite de 6 caracteres, link direto, acompanhamento de frequência e exportação em planilha `.xlsx`.

### 9. 🎨 Personalização & Acessibilidade
- **11 Estilos Visuais** e personalização cromática completa (Claro, Escuro, Sistema, AMOLED Puro e Círculo Cromático 360°).
- Gestos configuráveis nos leitores, fonte **OpenDyslexic**, suporte a `TextScaler` até `2.0x` e rótulos de acessibilidade.

---

## 📖 Manual do Usuário e Guia de Instalação

Consulte o guia completo de uso e instalação em:
- **[Manual do Usuário e Guia de Instalação](docs/05_Manual_do_Usuario_e_Guia_Instalacao.md)**

---

## 🎓 Contexto Acadêmico e Direitos Autorais

Projeto desenvolvido como **Trabalho de Conclusão de Curso (TCC)** na **Universidade Federal do Maranhão (UFMA)** por **Lucas Araújo**.

Este repositório destina-se exclusivamente à **distribuição oficial** da aplicação (versão Web via GitHub Pages e binários Android via Releases) e à documentação de uso. Todos os direitos reservados ao autor.
