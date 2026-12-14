# Jarvis OS — Contexto do projeto

## 1. Visão

Desenvolver um sistema inteligente para um smartwatch Android,
capaz de substituir parcialmente o smartphone durante atividades
cotidianas, especialmente deslocamentos e atividades universitárias.

O sistema deve oferecer comunicação, mobilidade e assistência
inteligente com uma interface adaptada a telas pequenas.

## 2. Motivação

- Reduzir a necessidade de carregar o smartphone.
- Aumentar a segurança durante deslocamentos.
- Manter acesso a serviços essenciais.
- Desenvolver um assistente pessoal inteligente.
- Explorar o desenvolvimento de sistemas Android.

## 3. Funcionalidades planejadas

### Comunicação

- Realizar e receber chamadas.
- Acessar mensagens do WhatsApp.
- Gerenciar notificações.
- Permitir comunicação sem depender do smartphone,
  quando suportado pelo hardware e pela rede.

### Assistente inteligente

- Interação por voz.
- Respostas utilizando inteligência artificial.
- Assistência contextual.
- Notificações proativas.
- Interação rápida com funcionalidades do sistema.

### Mobilidade

- Integração com o projeto Janela Solar.
- Consulta de rotas de transporte público.
- Informações sobre chegada dos ônibus.
- Recomendação do lado com menor exposição solar.

### Interface

- Interface própria adaptada ao smartwatch.
- Navegação simples e intuitiva.
- Acesso rápido às funções essenciais.
- Modo silencioso durante aulas.
- Baixo consumo de recursos.

## 4. Hardware

Dispositivo inicial: smartwatch Android, possivelmente S8 Ultra 4G.

O modelo exato e suas especificações ainda não foram confirmados.

Informações pendentes:

- Processador.
- Memória RAM.
- Armazenamento.
- Versão do Android.
- Resolução da tela.
- Capacidade da bateria.
- Compatibilidade com ADB.
- Sensores disponíveis.
- Estado do bootloader.
- Possibilidade de acesso root.

Nenhuma especificação deve ser considerada confirmada
antes da verificação física ou por software.

## 5. Requisitos de desempenho

- Autonomia desejada das 06h às 14h.
- Baixo consumo de bateria.
- Baixo consumo de memória RAM.
- Interface responsiva.
- Uso eficiente da conexão móvel.
- Minimização de processos em segundo plano.

## 6. Estratégia de desenvolvimento

Inicialmente, desenvolver uma solução sobre o Android existente.

Avaliar o uso de um aplicativo nativo e de um launcher personalizado.

Modificações profundas no sistema operacional serão consideradas
somente após a análise do hardware e dos riscos envolvidos.

Kotlin é a linguagem inicialmente considerada, mas a decisão
definitiva dependerá da avaliação técnica.

## 7. Desenvolvimento multiagente

- Codex: agente principal de implementação.
- Gemini: implementação paralela e análise técnica.
- Claude: revisão de código e análise arquitetural.
- ChatGPT: planejamento e apoio à coordenação.
- Usuário: responsável pelas decisões do projeto.

Os papéis podem ser redistribuídos conforme a necessidade.

## 8. Infraestrutura

- Git para controle de versão.
- GitHub privado para armazenamento remoto.
- Obsidian para visualização da memória compartilhada.
- Markdown para documentação persistente.
- AGENTS.md para instruções de desenvolvimento.
- Android Studio para desenvolvimento Android.
- GitHub Actions para futura integração contínua.

## 9. Prioridades

1. Viabilidade técnica.
2. Segurança e confiabilidade.
3. Produto funcional.
4. Autonomia de bateria.
5. Experiência do usuário.
6. Manutenibilidade.
7. Expansão de funcionalidades.

## 10. Filosofia de desenvolvimento

Priorizar inicialmente a entrega de um produto funcional,
utilizando agentes de IA com elevado grau de autonomia.

Manter o código organizado, documentado e compreensível,
permitindo que o usuário estude e assuma progressivamente
a manutenção do projeto.

Evitar complexidade prematura e decisões irreversíveis.