# Revisor de Drivers e Saúde do PC

Instruções em português para diagnosticar um PC Windows com um agente local do OpenBot. Você escolhe o que verificar e recebe um relatório que mostra o que foi medido, o que ficou pendente e qual ação merece atenção primeiro.

[Ver um diagnóstico de exemplo](exemplos/diagnostico-ficticio.md) · [Instalar no meu agente](#instalação)

## Por dentro de um diagnóstico

Imagine que você quer saber se já pode atualizar um driver. O agente reconhece a família da placa, mas não consegue identificar a revisão exata. É assim que essa dúvida aparece no relatório.

| Ação | O que o agente encontrou | Próximo passo |
| :--- | :--- | :--- |
| **01 · Driver** | A compatibilidade do pacote depende da revisão da placa. | Confirmar a revisão antes de indicar a atualização. |
| **02 · Temperatura** | O sensor não forneceu uma leitura. | Verificar se o sensor está disponível para coleta. |
| **03 · Programa instalado** | O editor está instalado e o histórico de uso é insuficiente. | Perguntar à pessoa se ela ainda usa o editor. |

*Exemplo fictício.* No painel avançado desse cenário, só **1 de 10 critérios** pôde ser avaliado. O relatório mostra essa cobertura junto do resultado para deixar visível quanto da máquina foi verificado.

## Instalação

Você precisa de um agente OpenBot local com acesso ao PC Windows que deseja analisar.

1. **Adicione as regras.** Incorpore o conteúdo de [AGENTS.md](AGENTS.md) às instruções existentes do agente, preservando as regras que já usa.
2. **Instale a skill.** Na pasta de skills do agente, crie a subpasta `analise-completa-de-pcs` e copie [SKILL.md](SKILL.md) para dentro dela.
3. **Inicie a conversa.** Envie a mensagem abaixo ao agente.

> Faça uma análise completa do PC.

No primeiro atendimento, selecione as categorias desejadas ou **Todas as opções**. O modo padrão termina com as ações numeradas. Se habilitar o modo avançado, o menu com dez módulos aparece depois do relatório inicial. Para aprofundar uma recomendação, peça **“Explique a ação 02 e como desfazê-la”**.

> [!NOTE]
> A seleção das categorias autoriza a coleta em modo de leitura. Alterações, testes de carga, agendamentos e exportações exigem autorização específica. As medições disponíveis dependem das permissões, ferramentas e sensores do PC.

## Como compartilhar

Para alguém instalar, envie o link deste repositório. Para mostrar o resultado, use o [relatório fictício completo](exemplos/diagnostico-ficticio.md), que também inclui um teste manual. Mantenha relatórios reais, registros e identificadores de dispositivos fora do repositório público.
