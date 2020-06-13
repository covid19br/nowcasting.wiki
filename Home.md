## Dados e códigos
* Estão estruturados em um meta-repo - detalhes [aqui](https://github.com/covid19br/central_covid/blob/master/README.md). 
* Essa estrutura é usada pela equipe pra manter todas as fontes de dados atualizadas, mas para um usuário ocasional, apenas o repo `nowcasting` é essencial.
* As funções compartilhadas são mantidas na pasta `fct/`, e concatenadas em `_src/funcoes.R` com o comando
```
for f in fct/*.R; do cat $f; echo; done > _src/funcoes.R
```

## Nowcasting
* Detalhes sobre o método, os scripts e a estrutura do repo [neste README](https://github.com/covid19br/nowcasting/blob/master/README.md) (**TO DO**: atualizar documentação do `update_nowcasting.R` e incluir descrição do `update_projecao_leitos.R`)
* Estrutura dos arquivos de output do nowcasting: veja os [detalhes](https://github.com/covid19br/covid19br.github.io/blob/master/dados/municipios/SP/Sao_Paulo/output_nowcasting/README.md)
* Formato de saída das tabelas em `tabelas_nowcasting_para_grafico`: veja [aqui](https://github.com/covid19br/central_covid/blob/master/dados_processados/nowcasting/municipios/SP/Sao_Paulo/tabelas_nowcasting_para_grafico/README.md)
* Rotinas para gerar produtos específicos são detalhadas no [Nowcaster's secret spellbook](wiki/Nowcaster's-secret-spellbook).

## Site
* Como alterar/adicionar novas páginas/atualizar plots: veja [este tutorial](https://github.com/covid19br/covid19br.github.io/blob/master/README.md) **Atenção**: parte de update e geração de novos plots está **desatualizada**.
