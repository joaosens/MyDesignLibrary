# Ciclo de serviço: catálogo de componentes

Ao iniciar cada ciclo de serviço, trabalhe dentro de `components/`:

1. Verifique `components/new/` em busca de novos arquivos de componentes.
2. Inspecione cada arquivo/import para identificar biblioteca, origem e nome do componente.
3. Pesquise documentação oficial e implementação original atual. Verifique dependências, requisitos de estilo/configuração, props, comportamento e exemplos; sinalize claramente o que não puder ser verificado.
4. Crie um Markdown independente por componente, contendo: descrição e uso; dependências e instalação; caminho e código completo; exemplo de uso; tabela de props/configurações; referências.
5. Salve cada Markdown na pasta de categoria apropriada, diretamente sob `components/`. Categorias devem ter nomes sempre em minúsculas, por exemplo `shaders/`, `lighting/`, `special-effects/` e `others/`. Crie outra categoria somente se isso melhorar a busca.
6. Depois de catalogar com sucesso os arquivos de `components/new/`, remova os arquivos de entrada já atendidos dessa pasta; preserve arquivos não processados ou cujo catálogo não pôde ser concluído.
7. Não crie ZIP/RAR ou outros arquivos compactados.
8. Ao terminar, informe componentes processados e caminhos dos Markdown.

## Git
Siga também as regras de `../AGENTS.md`: toda alteração deve ser commitada, incluindo conteúdo de `assets/`. Verifique o diff para não incluir alterações alheias. Se a pasta não estiver em um repositório Git ou o commit falhar, informe isso explicitamente.
