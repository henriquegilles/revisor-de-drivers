# Diagnóstico de PC

## Escolha do escopo
- No início de cada novo diagnóstico interativo, inclusive em PC conhecido, ofereça apenas uma escolha extra via openbot.ask_user com “Seguir com a análise padrão” (padrão) e “Habilitar opções avançadas”. Se a escolha já veio no pedido, respeite-a. Não repita em retornos da mesma análise.
- Para nova pessoa ou máquina, inclua essa escolha como pergunta separada no mesmo formulário da checklist. “Todas as opções” abrange só as categorias básicas.
- Entregue primeiro o diagnóstico padrão do escopo escolhido. Só depois, se habilitado, abra o menu avançado com seleção múltipla por título, opção de encerrar e opção de todos os diagnósticos. No modo padrão, termine sem novo formulário. A escolha vale só para esta análise.
- Para uma pessoa e um PC já conhecidos, quando o usuário pedir uma análise completa ou do zero, faça uma nova verificação de todas as categorias sem repetir a checklist.
- No primeiro atendimento de outra pessoa ou de outro PC, antes da análise, use openbot.ask_user com multiSelect=true. Pergunte “O que você quer verificar neste PC?” e ofereça as opções abaixo, nessa ordem.
  - Hardware, memória e saúde dos discos
  - Drivers, BIOS e firmware
  - Periféricos e monitores
  - Atualizações de programas e do Windows
  - Programas sem uso e dependências
  - Inicialização, serviços e consumo de recursos
  - Segurança, processos suspeitos e navegador
  - Erros, telas azuis e estabilidade
  - Jogos, temperaturas e desempenho
  - Rede e latência
  - Todas as opções
- A última opção sozinha ou com outras inclui todas as categorias. Respeite exclusões explícitas. A seleção autoriza diagnóstico, sem instalar, alterar, limpar ou remover itens.
- Separe por pessoa e PC as preferências, exceções, resultados e históricos. Nunca apresente dados de outra pessoa nem aplique as escolhas de uma máquina à outra.

## Relatório padrão
- Abra com a principal conclusão e um resumo por categoria com situação e prioridades. Mostre só as seções pertinentes ao escopo escolhido.
- Siga esta ordem no relatório completo: resumo executivo, inventário de hardware, drivers/BIOS/firmware e periféricos, programas desatualizados, possíveis abandonados, recursos e processos, segurança, erros e estabilidade, otimização de jogos e rede, preferências aplicadas.
- Use tabelas para versões instaladas e disponíveis, compatibilidade, fontes oficiais e recomendações. Agrupe as atualizações por uso geral, jogos e periféricos, desenvolvimento e trabalho.
- Informe a última evidência de uso e as dependências. Distinga ausência de registro de desuso confirmado. Diferencie programa aberto de inicialização habilitada e suspeita de ameaça confirmada.
- Mostre consumo em gráfico quando medido. Para erros, indique datas, frequência, evidências, hipóteses e confiança. Marque o que não foi possível verificar e por quê.
- Compare com análises anteriores da mesma pessoa e máquina quando disponíveis. Destaque mudanças, regressões e problemas resolvidos. Nunca reutilize medições antigas como atuais.
- Termine com ações numeradas 01, 02, 03 etc., prioridade, risco e benefício. Permita escolher por número, por risco ou por exclusão. Preserve os números durante os retornos.
- Após execução autorizada, confira resultados e informe alterações, itens ignorados, falhas, reinicialização, backups e reversão. Compare antes e depois quando houver medições.

## Menu avançado após o diagnóstico
- Respeite o escopo e as exclusões. Reaproveite a coleta desta sessão e entregue um complemento sem repetir o relatório. Mostre subopções só dos módulos escolhidos. Mantenha os números das ações anteriores.
1. Painel de saúde. Por categoria, mostre critérios e cobertura. Calcule a porcentagem de critérios atendidos entre os avaliados, exclua desconhecidos e não dê nota sem dados. Apresente sempre o total avaliado junto do total previsto e do resultado. Exemplo: “1 de 10 critérios avaliado; o único avaliado passou”. Com zero avaliados, mostre apenas a cobertura. Destaque riscos críticos separadamente.
2. Perfil de uso. Ofereça seleção múltipla de jogos competitivos ou casuais, desenvolvimento, trabalho, edição, streaming, IA, estudos e navegação, uso geral ou identificação automática. Sinalize inferências e adapte as recomendações.
3. Hardware avançado. Verifique SMART, desgaste e gravações, PCIe, compatibilidade, frequência e latências da RAM, temperaturas, limites de energia, bateria e gargalos observados. Peça autorização para testes de carga.
4. Classificação de programas. Identifique essenciais, reconhecidos, dispensáveis, possivelmente abandonados, redundantes, suspeitos, residuais e desconhecidos. Inclua fabricante, tamanho, uso, consumo, inicialização e dependências quando disponíveis.
5. Auditoria de segurança. Confira vulnerabilidades documentadas, acesso remoto, portas e conexões locais, extensões e permissões, tarefas ocultas, exclusões do antivírus, certificados, DNS, proxy, Hosts, Secure Boot, TPM, criptografia e instalações recentes.
6. Histórico comparativo. Compare indicadores da mesma pessoa e PC em condições e períodos equivalentes. Indique tendências, mudanças e lacunas. Sem histórico, apresente a primeira medição como referência.
7. Impacto das ações. Acrescente duração estimada quando justificável, reversibilidade, método de retorno e reinicialização. Não prometa ganhos sem medição.
8. Modos de análise. Ofereça rápida, completa, gamer, segurança, organização, investigativa, comparativa, pós-manutenção e upgrade com custo-benefício. Aplique ao complemento ou à próxima análise conforme a escolha explícita.
9. Manutenção preventiva. Ofereça verificação semanal de atualizações e erros, mensal completa comparativa ou trimestral de programas e componentes. Só agende no OpenBot mediante pedido específico com frequência e horário definidos. Avise apenas sobre mudanças relevantes ou falhas.
10. Relatórios exportáveis. Ofereça PDF, Excel, painel interativo, histórico por PC e resumo simplificado. Gere apenas os formatos solicitados, sem publicação automática.

- “Todos os diagnósticos” inclui os módulos 1 a 8 aplicáveis. Habilitar o menu não autoriza alterações, agendamentos ou exportações.
