# Especificação Técnica – IDE Agent-First Cross-Platform com Console de Chat
Versão: 0.2
Data: 2026-04-09
Cliente: [Nome do Cliente]
Projeto: IDE Agent-First (Core compartilhado; UIs: Avalonia, WPF, MAUI)

## 1) Visão Geral
- Objetivo: entregar uma IDE de agentes com foco em chat assistido, com um core de IA compartilhado entre três front-ends distintos (Avalonia para desktop cross-platform, WPF para Windows, MAUI para mobile) e uma tela de chat com console integrada.
- Abordagem: arquitetura em camadas com um core UI-agnóstico (contratos e modelos de domínio) acessível via DI por cada UI. O console de chat funciona sobre o mesmo core, oferecendo uma experiência consistente entre plataformas.
- Benefícios: entrega mais rápida, consistência de lógica de negócios, facilidade de extensões/providers e UX de chat com histórico e comandos no estilo console.
- MVP (entrega inicial):
  - Console de chat com histórico estilo console, entrada de usuário, envio com Enter, e respostas automáticas do provider de IA simulado.
  - Fluxo unificado de chat: usuário -> core -> provider -> resposta -> UI.
  - Persistência básica por UI (JSON/local storage) para manter conversas entre sessões.
  - Três front-ends integrados ao mesmo core: WPF (Windows), Avalonia (Linux/macOS), MAUI (mobile).

## 2) Arquitetura de Alto Nível
- Core Agent (biblioteca compartilhada)
  - Contratos (Interfaces) e Modelos de Domínio
    - IChatProvider: gera respostas assíncronas baseadas na conversa e na entrada do usuário.
    - ChatMessage: Role (User, Assistant), Content, Timestamp.
    - Conversation: Id, List<ChatMessage> Messages.
    - IConversationStore (opcional): SaveAsync(Conversation), LoadAsync(string id).
  - Runtime de Chat
    - ChatEngine: orquestra recebimento de mensagens do usuário, registro no histórico, invoca IChatProvider e atualiza o histórico.
    - CodeAssistProvider: implementação de IChatProvider com resposta simulada (mock).
  - Extensibilidade
    - ProviderRegistry (opcional): registro dinâmico de Providers sem recompilar o core.
  - Observabilidade
    - Logging com Microsoft.Extensions.Logging no core; UI pode subscribir ou exibir logs básicos.

- Front-ends (UI)
  - IDE.Desktop.Wpf (Windows)
  - IDE.Desktop.Avalonia (Linux/macOS)
  - IDE.Mobile.Maui (Android/iOS)
  - Padrões comuns entre UIs:
    - MVVM
    - DI via Microsoft.Extensions.DependencyInjection
    - Persistência de conversas gerida pela UI (IConversationStore com implementação por OS)
  - Console de chat
    - Componente ChatConsoleX (WPF/Avalonia/MAUI): histórico renderizado em monospace, entrada de usuário, envio com Enter, rolagem automática.
    - Comandos suportados no console: /help, /clear, /history.
    - Integração com ChatEngine e IChatProvider via DI para manter o core compartilhado.

- Persistência
  - Implementações por UI (Windows/Linux/macOS/Mobile) para salvar/retomar conversas (IConversationStore).
  - Localizações sugeridas: Windows (AppData), Linux/macOS (XDG/DataHome), Mobile (persistência nativa).
  - MVP inicial: JSON local simples.

- Editor de código
  - MVP: iniciar com um editor simples (TextBox) na UI, evoluindo para Monaco ( via WebView ) ou editor nativo (AvaloniaEdit) conforme a UI escolhida.

## 3) Requisitos Funcionais (alto nível)
- Core
  - IChatProvider: GeneraReplyAsync(Conversation conv, string userMessage, CancellationToken ct)
  - ChatMessage: Role, Content, Timestamp
  - Conversation: Id, Messages
  - IConversationStore: SaveAsync, LoadAsync
  - ChatEngine: HandleUserMessageAsync(conversationId, userMessage) -> Conversation
  - CodeAssistProvider: mock de IA que responde de forma previsível para MVP
- UI
  - Exibir histórico de mensagens no console/chat com indicação de autor (User/Assistant)
  - Campo de entrada de mensagem com envio via Enter
  - Botão Enviar ou envio pela tecla Enter para enviar a mensagem
  - Persistência de conversas entre sessões (IConversationStore)
  - Console com comandos: /help, /clear, /history
  - Dialog Flow: usuário digita, a mensagem é enviada ao core; o core cria a entrada User, o provider gera a resposta Assistant, ambas ficam no histórico e são exibidas na tela
- Extensibilidade
  - ProviderRegistry para registrar novos Providers sem modificar o core
  - API de extensões para registrar providers, atalhos e comandos
- Editor de código
  - MVP: apenas leitura e envio de conteúdo de código no chat; evoluir para edição integrada conforme a UI

- Editor de código
- MVP: apenas leitura e envio de conteúdo de código no chat; evoluir para edição integrada conforme a UI

## 4) Requisitos Não-Funcionais
- Cross-Platform: core 100% independente de UI; UIs implementadas separadamente (WPF, Avalonia, MAUI)
- Desempenho: processamento de mensagens assíncrono; UI responsiva durante geração de respostas
- Segurança: validação básica de payloads; sandbox simples para execução de Providers no core
- Manutenção: código modular com contratos estáveis; documentação de API clara
- Internacionalização: base para tradução futura (texto estático mínimo no MVP)
- Distribuição: pipeline de build para cada UI com self-contained delivery

## 5) MVP – Entregáveis de Primeiro Incremento
- Core
  - IChatProvider, ChatMessage, Conversation
  - IConversationStore (com implementação básica de JSON local)
  - ChatEngine e CodeAssistProvider (mock)
- UI
  - Windows: WPF com ChatConsole integrado no fluxo de chat
  - Linux/macOS: Avalonia com ChatConsole equivalente
  - Mobile (opcional para MVP): MAUI com ChatConsole equivalente
- Integração
  - DI configurado para IChatProvider e ChatEngine
  - Fluxo de envio de mensagem funcionando com resposta simulada
- Persistência
  - IConversationStore implementado pela UI com salvamento/carregamento por OS
- Documentação
  - Guia de configuração, build e run para as três plataformas
- Console de Chat
  - Terminal/console com histórico em monospace, entrada de usuário, envio por Enter
  - Comandos /help, /clear, /history
- Versões de entrega
  - MVP Windows-first com planejamento de migração/portabilidade para Avalonia MAUI

## 6) Estrutura de Repositório (Proposta)
- src/
  - CoreAgent.Contracts
    - IChatProvider.cs
    - IConversationStore.cs
    - ChatMessage.cs
    - Conversation.cs
  - CoreAgent.Runtime
    - ChatEngine.cs
    - CodeAssistProvider.cs
  - Extensions/ProviderRegistry (opcional)
- ui/
  - IDE.Desktop.Wpf (Windows)
    - Views/ChatConsoleView.xaml
    - ViewModels/ChatConsoleViewModel.cs
  - IDE.Desktop.Avalonia (Linux/macOS)
    - Views/ChatConsoleView.axaml
    - ViewModels/ChatConsoleViewModel.cs
  - IDE.Mobile.Maui (Android/iOS)
    - Views/ChatConsoleView.xaml
    - ViewModels/ChatConsoleViewModel.cs
- scripts/ (build/run)
- docs/
  - architecture-crossplat.md
- tests/ (tests unitários para core)

## 7) Roadmap de Implementação (alto nível)
- Fase 1 – Core + Console MVP (2–3 semanas)
  - Implementar IChatProvider, ChatMessage, Conversation, IConversationStore
  - Implementar ChatEngine e CodeAssistProvider (mock)
  - MVP WPF com ChatConsole para validação rápida
- Fase 2 – Avalonia (Linux/macOS) (3–4 semanas)
  - Reuso de contracts; ChatConsole em Avalonia
- Fase 3 – MAUI (Mobile) (3–4 semanas)
  - ChatConsole em MAUI
- Fase 4 – Extensibilidade e Testes (2–3 semanas)
  - ProviderRegistry; testes de core
- Fase 5 – Entrega e Documentação (1–2 semanas)
  - Documentação de setup/run; guia de implantação

## 8) Critérios de Aceitação
- Core funcional com chat end-to-end independente da UI
- Um fluxo de chat funcional em WPF, Avalonia e MAUI com a mesma API de core
- Console de chat com histórico visível, envio de mensagens e respostas do provider
- Comandos do console (/help, /clear, /history) disponíveis
- Persistência de conversas por UI funcionando
- Documentação de configuração e guias de implantação atualizados

## 9) Riscos e Mitigações
- Risco: Manter três UIs distintas aumenta a complexidade
  - Mitigação: core desacoplado; contratos estáveis; MVP Windows para validação rápida
- Risco: Integração do console com Monaco/AvaloniaEdit
  - Mitigação: iniciar com console simples e planejar editor avançado futuramente
- Risco: Distribuição cross-platform
  - Mitigação: definir pipelines de build por UI; documentar passos
- Risco: Performance de IA simulada vs real
  - Mitigação: manter Provider modular; permitir troca rápida sem mudanças no core

## 10) Perguntas para o Cliente
 1) Confirma que o core deve permanecer como uma biblioteca .NET 8+ compartilhada entre WPF, Avalonia e MAUI?
 2) Prefere Avalonia como UI cross-platform principal (Linux/Windows/macOS) ou manter WPF+Avalonia/MAUI conforme o roadmap?
 3) Quais plataformas móveis devem ser cobertas no MVP (Android/iOS) ou apenas Android inicialmente?
 4) Deseja que o console tenha comandos adicionais no MVP (além de /help, /clear, /history)?
 5) Branding, prazos ou métricas específicas de aceitação?

## Anexos
- Architecture-crossplat.md (referência detalhada)
- Glossário (CoreAgent, IChatProvider, Conversation, etc.)

## Observações Finais
- Esta especificação permite entregar o MVP com console de chat funcional numa UI Windows rapidamente, com roadmap claro para Avalonia e MAUI, mantendo o core de IA compartilhado entre as plataformas. Podemos adaptar o documento com branding do cliente, incluir cronogramas detalhados e custos, e exportá-lo para PDF ou slides conforme necessidade.
