Maiores informações sobre cada algoritmo, incluindo referências e código-fonte estão disponíveis no portal na aba de "Experimentos".

## Agrupamento

### Friends-of-Friends

Friends-of-Friends é um algoritmo de agrupamento para identificar estruturas no universo de acordo com um parâmetro (R) chamado *raio de percolação*, que determina o comprimento de ligação entre pares de partículas. Como entrada, o algoritmo recebe um arquivo com dados de matéria escura de simulações com N-corpos, representados por uma lista de partículas com suas respectivas posições em um espaço tridimensional (x, y, z) e demais informações físicas sobre elas.

A ideia básica deste algoritmo é: Considere uma esfera de raio R ao redor de cada partícula. Se houver outras partículas dentro dessa esfera, elas serão consideradas pertencentes ao mesmo grupo e serão chamadas de amigas. Em seguida, uma esfera é desenhada em torno de cada amiga e o procedimento continua usando a regra de “qualquer amiga de minha amiga é minha amiga”. O procedimento termina quando nenhuma nova partícula amiga possa ser adicionado ao grupo.

## Processamento de imagem

### Wavelets

