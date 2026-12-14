IdkBot — Project Context

1. Sobre o projeto

Nome: IdkBot
Repositório: deltaguy1591-beep/IdkBot
Visibilidade: Público
Objetivo: Criar um bot para WhatsApp open source, modular, personalizável e fácil de instalar.

O IdkBot será desenvolvido para que qualquer pessoa possa baixar o projeto pelo GitHub, configurar e executar localmente ou em um servidor.

2. Objetivos principais

- Ter uma arquitetura modular e organizada.
- Permitir ativar e desativar funcionalidades individualmente.
- Facilitar a instalação e configuração.
- Oferecer suporte a português e inglês.
- Ser seguro, estável e fácil de manter.
- Permitir contribuições de outros desenvolvedores.

3. Funcionalidades planejadas

Sistema de figurinhas

- Criar figurinhas a partir de imagens.
- Criar figurinhas a partir de vídeos.
- Converter vídeos em figurinhas por meio de links compatíveis.
- Personalizar metadados das figurinhas, como nome do pacote e autor.
- Permitir campos vazios quando aplicável.

- Criar figurinhas sonoras, associando um áudio opcional a cada figurinha.

Observação sobre figurinhas sonoras: a documentação oficial para pacotes de figurinhas de terceiros permite um som opcional por figurinha. O áudio deve ter até 10 segundos e até 1 MB, em Opus dentro de Ogg (`.opus`) ou AAC dentro de MP4 (`.m4a`); Opus é recomendado. A compatibilidade documentada requer WhatsApp para Android 2.26.48.10 ou superior, ou WhatsApp para iOS 2.26.48.23 ou superior. Um pacote pode misturar figurinhas com e sem som, mas não pode misturar figurinhas estáticas e animadas. Utilizar apenas áudios próprios ou autorizados.

Importante: o suporte documentado para pacotes de terceiros não confirma, por si só, o envio direto de figurinhas sonoras pelo Baileys. Essa integração deverá ser verificada separadamente no ADR-001 e no spike, quando autorizados.

Downloads e conversões

- Baixar vídeos de plataformas compatíveis, respeitando suas regras.
- Converter mídias em formatos compatíveis.
- Baixar músicas somente de fontes autorizadas.

Texto e caracteres

- Biblioteca de caracteres especiais Unicode.
- Gerador de textos estilizados.
- Diferentes estilos de fontes e símbolos.

Moderação de grupos

- Ferramentas de administração.
- Configurações personalizáveis.
- Sistema de permissões.
- Proteção contra spam e abuso.

Jogos

- Jogos interativos em grupos.
- Comandos de entretenimento.
- Sistema expansível para novos jogos.

4. Tecnologias planejadas

Tecnologias consideradas:

- Node.js: núcleo principal do bot.
- JavaScript: linguagem principal.
- Python: processamento de imagens, vídeos e outras mídias.
- SQLite: banco de dados inicial.
- PostgreSQL: possibilidade de uso futuro.
- Docker: facilitar instalação e execução.

As versões e dependências deverão ser documentadas e fixadas quando o desenvolvimento começar.

5. Integração com WhatsApp

Biblioteca inicialmente recomendada: Baileys.

Recomendação arquitetural:

Utilizar uma camada de abstração chamada "Transport".

O núcleo do bot não deve depender diretamente do Baileys.

Uma integração alternativa, como a API oficial do WhatsApp, poderá ser considerada futuramente.

Importante:

- Baileys não é uma integração oficial da Meta.
- Existe risco de desconexão ou restrições na conta.
- Respeitar os termos de uso e evitar spam.
- Proteger credenciais e sessões.
- Utilizar somente o pacote oficial "@whiskeysockets/baileys".

A decisão definitiva deverá ser registrada no ADR-001.

6. Arquitetura planejada

Estrutura inicial sugerida:

IdkBot/

- src/
  - core/
  - transport/
  - commands/
  - modules/
  - config/
  - storage/
- python/
  - media/
  - image_processing/
  - video_processing/
- tests/
- docs/
- scripts/
- .env.example
- package.json
- requirements.txt
- Dockerfile
- docker-compose.yml
- PROJECT_CONTEXT.md
- ROADMAP.md
- README.md
- LICENSE

A estrutura poderá evoluir conforme as necessidades do projeto.

7. Modularidade

Cada funcionalidade deverá ser independente sempre que possível.

O sistema deverá permitir:

- Ativar módulos individualmente.
- Desativar módulos individualmente.
- Configurar funcionalidades.
- Registrar comandos de maneira organizada.
- Evitar dependências desnecessárias entre módulos.

Não implementar um sistema complexo de plugins externos antes de existir necessidade real.

8. Idiomas

Idiomas planejados:

- Português (principal).
- Inglês.

As mensagens do bot deverão utilizar um sistema de internacionalização, evitando textos fixos espalhados pelo código.

9. Segurança

Regras obrigatórias:

- Nunca armazenar senhas ou tokens diretamente no código.
- Nunca enviar arquivos ".env" ou sessões do WhatsApp ao GitHub.
- Validar links e arquivos recebidos.
- Limitar tamanho e duração de arquivos processados.
- Evitar execução de comandos externos inseguros.
- Implementar permissões para comandos administrativos.
- Aplicar limites de uso para evitar spam.
- Proteger dados dos usuários.

10. Licença

Licença considerada: MIT.

A decisão deverá ser confirmada antes da primeira publicação pública.

11. Organização do desenvolvimento

Responsabilidades:

Responsável pelo projeto:

- Define prioridades.
- Aprova funcionalidades.
- Aprova mudanças importantes.
- Decide a direção do projeto.

Claude:

- Implementação de funcionalidades.
- Criação e organização de arquivos.
- Desenvolvimento de testes.
- Atualização da documentação.

ChatGPT:

- Revisão de arquitetura.
- Análise de código.
- Identificação de erros e riscos.
- Sugestões de melhorias.
- Revisão de documentação e testes.

GitHub:

- Repositório central.
- Histórico de alterações.
- Controle de versões.
- Organização das contribuições.

12. Regras para os assistentes

1. Sempre consultar este arquivo antes de propor mudanças arquiteturais.
2. Não alterar decisões importantes sem aprovação do responsável.
3. Não implementar funcionalidades fora do escopo sem discutir primeiro.
4. Não criar arquivos desnecessários.
5. Explicar mudanças importantes.
6. Priorizar código organizado, seguro e documentado.
7. Não duplicar funcionalidades já existentes.
8. Atualizar a documentação quando decisões forem modificadas.
9. Não presumir que funcionalidades planejadas já foram implementadas.
10. Não realizar alterações no repositório sem autorização explícita.

13. Estado atual do projeto

Fase: Planejamento e estruturação inicial.

Prioridade inicial: Sistema de figurinhas.

Próximas atividades:

1. Criar e revisar este documento.
2. Elaborar o ADR-001 sobre o transporte WhatsApp.
3. Definir a árvore de diretórios.
4. Preparar a estrutura inicial.
5. Implementar o ciclo de vida do bot.
6. Criar o registro de comandos.
7. Desenvolver o primeiro módulo de figurinhas.

14. Regra principal

O IdkBot deve ser desenvolvido pensando em manutenção, segurança, modularidade e facilidade de uso.

Toda decisão importante deve ser documentada para que todos os colaboradores trabalhem seguindo a mesma direção.
