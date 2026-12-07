# Desafio 02 — Para onde vai o lixo de Belo Horizonte? (2019–2022)

**Autor(a):** Nicolas Cristhian Lima Araújo — entrega individual

## A base
Destinação de resíduos de Belo Horizonte: cada linha é um registro mensal com a massa (em toneladas) de um tipo de resíduo enviada a um destino. São 7.782 linhas e 13 colunas, de 2007 a 2022. A análise usa o recorte **2019–2022** (1.998 registros depois da limpeza), que é o período que dá nome ao arquivo e tem estrutura estável.

**Fonte:** [[Destinação de resíduos sólidos](https://dados.gov.br/dados/conjuntos-dados/destinacao-de-residuos-solidos)].

## Perguntas
1. Para onde vai o resíduo? Qual a participação de cada destinação (aterro, inertes, reciclagem, compostagem, coleta seletiva...)?
2. A quantidade enviada ao aterro diminuiu entre 2019 e 2022?
3. Chega mais lixo urbano ao aterro na estação chuvosa (out–mar) do que na seca (abr–set)? **(teste de hipótese)**

## Principais conclusões
- Cerca de **81%** da massa destinada foi para o aterro e **16%** para disposição de inertes. Coleta seletiva, compostagem, reciclagem e recuperação energética somam menos de **3%**.
- O aterro recebeu cerca de **10% menos** em 2022 do que em 2019. Resultado inesperado: o total de 2020 ficou acima de 2019, mas o excesso está no primeiro trimestre; de abril a dezembro de 2020 a média mensal de resíduo urbano foi praticamente igual à de 2019.
- Na estação chuvosa, o aterro recebe em média **9,7% mais** resíduo urbano que na seca (teste t de Welch, valor-p ≈ 2,5 × 10⁻⁸), diferença presente nos quatro anos e que resiste a outras verificações (Mann-Whitney; sem dezembro/janeiro; sem 2020). **É associação, não prova de causa**: a base não tem dados de chuva, e parte do efeito pode vir das festas de fim de ano.
- Dois cuidados na limpeza: os valores **negativos** na massa são ajustes contábeis (a poda "se anula" mês a mês entre inertes e aterro), por isso foram mantidos; e os anos de 2007 a 2012 têm outra forma de registro, por isso ficaram fora da análise.

## Arquivos
- `desafio02_destinacao_residuos.ipynb`: notebook com a análise completa, executado e comentado
- `dados/2019-2022-destinacaoderesiduos.csv`: base original, **sem alterações**
- `dados/destinacao_residuos_tratado.csv`: base depois da limpeza (todos os anos)
- `requirements.txt`: bibliotecas necessárias para rodar o notebook

## Como rodar

### Só para ver
Clique em `desafio02_destinacao_residuos.ipynb` aqui no GitHub. O notebook aparece com todas as tabelas e gráficos, sem instalar nada.

### No seu computador
Você precisa do [Python](https://www.python.org/downloads/) 3.10 ou mais novo.

1. Baixe o repositório: botão **Code → Download ZIP** (e descompacte), ou use `git clone`.
2. Abra o terminal **dentro da pasta do projeto** e instale as bibliotecas:
   ```
   pip install -r requirements.txt
   ```
3. Abra o Jupyter:
   ```
   python -m jupyter lab
   ```
4. Clique em `desafio02_destinacao_residuos.ipynb` e use **Run → Run All Cells**.

> O notebook precisa estar na mesma pasta que a pasta `dados/`. Se mover o `.ipynb` sozinho, ele não encontra os dados.

### No Google Colab
Abra o notebook no Colab, envie a pasta `dados/` (com os dois arquivos) para o ambiente e use **Ambiente de execução → Executar tudo**.

### Observação sobre o arquivo original
O CSV original usa codificação **cp850**, separador `;` e vírgula como decimal. O notebook já lê com `encoding='cp850', sep=';', decimal=','`.
