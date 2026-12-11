# Joca Plugins

Catálogo de aplicativos do Joca para agentes de clínicas veterinárias. Cada pasta em `plugins/` é um plugin no formato Agent Plugins: um `plugin.json`, habilidades em `skills/` e, quando há integração, um `mcp.json` que aponta para um servidor MCP seguro (HTTPS) do Joca.

O índice que o Joca lê é `.cursor-plugin/marketplace.json`.

## Plugins

| Plugin | O que faz | Estado |
|---|---|---|
| `joca-agendamento` | Regras de atendimento para marcar consultas: coletar dados, conferir cadastro, oferecer só horários reais e só confirmar com o identificador devolvido. | Disponível (habilidade) |
| `joca-atendimento` | Atender tutores com acolhimento: urgência primeiro, só o que a clínica informou, sem diagnóstico, passagem para a equipe. | Disponível (habilidade) |
| `joca-retornos` | Lembretes de retorno, vacina e vermífugo, com horário certo e respeito a quem não quer receber. | Disponível (habilidade) |
| `joca-documentos` | Rascunho de atestado, termo e orientações para o veterinário revisar e assinar. | Disponível (habilidade) |
| `joca-resumo-semanal` | Resumo da semana para o dono, com o que precisa de decisão. | Disponível (habilidade) |

## Em preparação
AgendaMedx (agenda), Elor.ia (atendimento), Hub com SimplesVet (tutores e pets), DocMedx e Assinia (documentos), Estante (parceiros).

## Regras deste repositório
- Só metadados e habilidades. Nunca chaves, senhas, preços, nem dados de clínicas.
- Cada integração é um servidor MCP em HTTPS com autenticação por clínica; a credencial fica no cofre da clínica.
