# RPI Task Plan

- Task: Crie um novo mode C:\Users\Wesley Marinho\Documents\Projetos Gerais\codeseek-marketplace\modes especializado em Debbug avançado e melhore o Mode de test
- Strategy: quick | Phase: verification | Steps: 6/6
- Council runs: 1
- Last update: 2026-04-07T00:42:47.310Z

## Steps
- [x] 1. Inspecionar a pasta modes e identificar o formato, arquivos obrigatórios, convenções de naming e parâmetros usados pelos modes existentes, com foco especial no mode de test atual. (discovery)
       Outcome: Read 3 files
       Tools: update_todo_list, read_file
- [x] 2. Analisar o mode de test para localizar lacunas práticas: escopo insuficiente, instruções pouco objetivas, ausência de estratégia de verificação, pouca cobertura de edge cases ou integração fraca com f (discovery)
       Outcome: Read 2 files
       Tools: read_file
- [x] 3. Definir a especificação do novo mode de debug avançado, incluindo objetivo, gatilhos de uso, fluxo de investigação, priorização de hipóteses, coleta de evidências, isolamento de causa raiz, validação  (planning)
       Outcome: update_todo_list completed
       Tools: read_file, update_todo_list
- [x] 4. Implementar o novo mode especializado em debug avançado dentro de C:\Users\Wesley Marinho\Documents\Projetos Gerais\codeseek-marketplace\modes, seguindo exatamente o schema e o padrão dos demais modes (implementation)
       Outcome: apply_patch completed
       Tools: read_file, search_files, update_todo_list, apply_patch
- [x] 5. Refatorar e melhorar o mode de test para torná-lo mais prescritivo e útil na execução, cobrindo testes unitários, integração, regressão, cenários limite, critérios de aceitação e validação pós-alteraç (implementation)
       Outcome: apply_patch completed
       Tools: apply_patch
- [x] 6. Validar ambos os modes verificando consistência estrutural, aderência ao schema esperado, compatibilidade com o projeto e clareza operacional para uso prático. (verification)
       Outcome: Executed: cd bin && npx tsx generate-modes-marketplace.ts
       Tools: execute_command

## Flow Rules
- Keep implementation and decisions synchronized with the current phase.
- Persist durable knowledge in findings and progress files.
- Keep execution_trace.jsonl updated for replay and auditability.
- Completion is allowed only after verification gate succeeds.
