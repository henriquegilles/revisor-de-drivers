# Revisor de Drivers e Saúde do PC para Windows

Modelo em português para orientar um agente OpenBot no diagnóstico de PCs com Windows. O agente organiza as evidências e apresenta ações numeradas por prioridade, risco e benefício.

## Exemplo de resultado

> PC fictício: a revisão da placa é desconhecida. A indicação de driver fica pendente até confirmar o modelo. Temperatura indisponível nesta coleta.

Veja o [diagnóstico fictício com critérios de teste](exemplos/diagnostico-ficticio.md).

## Compartilhamento

Compartilhe o link deste repositório. Cada pessoa instala as instruções no próprio agente local e escolhe o escopo no computador que deseja verificar. Use o exemplo fictício para demonstrar o resultado em público.

## Como usar

1. Use um agente local com acesso ao computador que será analisado. Incorpore as regras de [AGENTS.md](AGENTS.md) às instruções do agente, preservando as regras existentes.
2. Crie a pasta `analise-completa-de-pcs` na pasta de skills do agente e copie [SKILL.md](SKILL.md) para dentro dela.
3. Peça **“Faça uma análise completa do PC”**. No primeiro atendimento, selecione as categorias desejadas ou **Todas as opções**.
4. Escolha a análise padrão ou habilite as opções avançadas. O menu com dez módulos aparece somente depois do relatório inicial.

## Como interpretar o resultado

O relatório separa medições, hipóteses e dados indisponíveis. Para aprofundar um achado, peça, por exemplo, “Explique a ação 02 e como desfazê-la”.

O repositório contém instruções para o agente. A coleta depende das ferramentas, permissões e sensores disponíveis. O diagnóstico começa em modo somente leitura. Alterações, testes de carga, agendamentos e exportações exigem autorização específica.

Mantenha relatórios, registros e identificadores de dispositivos fora do repositório público.
