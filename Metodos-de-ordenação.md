1. [**Bubble Sort (Ordenação Bolha):**](https://github.com/JordaneAndradeSoares/LIXO/blob/main/bolha%205.c)
   - **Princípio:** Compara elementos adjacentes e os troca se estiverem na ordem errada, repetindo esse processo até que nenhum elemento precise ser trocado. Usa um for dentro de um while.
   - **Pior Caso:** O(n^2) - ocorre quando o array está completamente desordenado, exigindo trocas em cada passagem.
   - **Melhor Caso:** O(n) - ocorre quando o array já está ordenado, mas ainda assim, o algoritmo precisa percorrer o array para confirmar que está ordenado.
   - **Caso Médio:** O(n^2) - em média, o desempenho é quadrático.
   - **Estabilidade:** Estável - a ordem relativa de elementos iguais é preservada.
   - **Quando usar:** Geralmente não é recomendado para conjuntos de dados grandes devido à sua complexidade quadrática. Pode ser útil em casos simples ou quando é necessário um algoritmo simples de implementar.

2. [**Insertion Sort (Ordenação por Inserção):**](https://github.com/JordaneAndradeSoares/LIXO/blob/main/insercao.c)
   - **Princípio:** Constrói gradualmente uma sequência ordenada, inserindo cada elemento na posição correta em relação aos elementos já ordenados. Usa um while dentro de um for.
   - **Pior Caso:** O(n^2) - ocorre quando o array está completamente desordenado.
   - **Melhor Caso:** O(n) - ocorre quando o array já está quase totalmente ordenado.
   - **Caso Médio:** O(n^2) - em média, o desempenho é quadrático.
   - **Estabilidade:** Estável.
   - **Quando usar:** Eficiente para conjuntos de dados pequenos ou quase ordenados. Pode ser útil em situações onde os dados são inseridos continuamente.

3. [**Selection Sort (Ordenação por Seleção):**](https://github.com/JordaneAndradeSoares/LIXO/blob/main/selecao.c)
   - **Princípio:** Itera sobre o array, selecionando o menor (ou maior) elemento e trocando-o com o primeiro elemento não ordenado. Usa um for dentro de um for.
   - **Pior Caso:** O(n^2) - ocorre independentemente do estado inicial do array.
   - **Melhor Caso:** O(n^2) - não há otimização significativa em relação ao pior caso.
   - **Caso Médio:** O(n^2) - em média, o desempenho é quadrático.
   - **Estabilidade:** Não estável - a ordem relativa de elementos iguais pode ser alterada.
   - **Quando usar:** Semelhante ao Bubble Sort, não é eficiente para conjuntos de dados grandes. Pode ser útil em casos onde a troca de elementos é mais custosa do que a comparação.

4. [**Shell Sort:**](https://github.com/JordaneAndradeSoares/LIXO/blob/main/shell.c)
   - **Princípio:** Variação do Insertion Sort que divide o array em gaps e ordena sub-arrays, reduzindo gradualmente os gaps até a ordenação final. Usa 3 for um dentro do outro.
   - **Pior Caso:** Depende da sequência de gaps escolhida; geralmente O(n log n) ou pior.
   - **Melhor Caso:** O(n log n) - depende da escolha de uma boa sequência de gaps.
   - **Caso Médio:** Depende da sequência de gaps escolhida; geralmente O(n log n) ou pior.
   - **Estabilidade:** Geralmente não estável, depende da implementação.
   - **Quando usar:** Melhora a eficiência do Insertion Sort, sendo útil em conjuntos de dados moderadamente grandes. Pode ser uma escolha intermediária entre algoritmos de complexidade quadrática e logarítmica.

5. [**Quicksort:**](https://github.com/JordaneAndradeSoares/LIXO/blob/main/quick.c)
   - **Princípio:** Utiliza a estratégia de divisão e conquista, escolhendo um pivô e rearranjando os elementos em relação a esse pivô. Usa duas funções que chamam uma a outra.
   - **Pior Caso:** O(n^2) - ocorre quando a escolha do pivô é inadequada, levando a partições desequilibradas.
   - **Melhor Caso:** O(n log n) - ocorre quando o pivô divide o array aproximadamente ao meio.
   - **Caso Médio:** O(n log n) - em média, o desempenho é muito bom, especialmente com escolha de pivôs eficientes.
   - **Estabilidade:** Geralmente não estável, depende da implementação.
   - **Quando usar:** É um algoritmo eficiente para conjuntos de dados grandes. A escolha do pivô é crucial; implementações otimizadas e escolha inteligente do pivô (como o pivô de mediana) podem melhorar o desempenho. É frequentemente usado em aplicações gerais.


6. [**Heap Sort:**](https://github.com/JordaneAndradeSoares/LIXO/blob/main/heap.c)
   - **Princípio:** Utiliza uma estrutura de heap para organizar os elementos do array, repetidamente extrai o máximo (ou mínimo) do heap para ordenar. Usa duas funções que ficam chamando elas mesmas.
   - **Pior Caso:** O(n log n) - o desempenho é eficiente em todos os casos.
   - **Melhor Caso:** O(n log n) - o desempenho é eficiente em todos os casos.
   - **Caso Médio:** O(n log n) - em média, o desempenho é muito bom.
   - **Estabilidade:** Não estável.
   - **Quando usar:** Eficiente em conjuntos de dados grandes. É útil quando a estabilidade não é uma preocupação e quando você precisa de um desempenho consistente em diferentes cenários. Também pode ser usado para criar uma fila de prioridade.




  

