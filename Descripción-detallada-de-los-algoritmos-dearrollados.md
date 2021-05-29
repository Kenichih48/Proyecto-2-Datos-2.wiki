## Algoritmo de Pathfinding A*
## Algoritmo de Backtracking
## Algoritmo Genetico
Se desarrollo un algoritmo genetico que se encargara de recibir una matriz de una imagen desordenada y por medio de mutaciones y cruces el algoritmo es capaz de elegir las mejores mutaciones y cruces en una generacion para poder ordenar la imagen a la imagen original. El crossover se basa en agarrar las imagenes con posiciones muy cercanas a la original y cambiarlas para que se asemeje mas la imagen original en la matriz, mientras que la mutacion se basa en cambiar aleatoriamente dos imagenes de posiciones.
```c++
//Functions of the genetic algorithm
void sortFitness(List<MatrixNode<int>*>* list)
void loadFitness(Matrix<int>* matrix)
Matrix<int>* crossover(Matrix<int>* matrix, List<MatrixNode<int>*>* list)
void mutation(int numPieces, Matrix<int>* matrix)

//Crossover
matrix = crossover(matrix,listFitness);

//Mutation
if(listMutations->getSize() != 0) {
    listMutations->delAll();
    listMutations = new List<int>();
}
mutation(numPieces,matrix);

//Adds new generation
listGenerations->addData(matrix);
generation++;

//Calculates the function fitness of the new generation
listFitness->delAll();
listFitness = new List<MatrixNode<int>*>();
loadFitness(listGenerations->getDataPos(generation));
...
```
### Algoritmo para partir y desordenar la imagen del Genetic Puzzle
Se desarrollo un algoritmo que se encargara de recibir la cantidad de piezas que se requiere partir la imagen y crear una matriz con las piezas creadas y desordenas para que el algoritmo genetico se encargara de ordenarlas y que el algoritmo de dibujar la matriz pudiera leer dicha matriz de piezas. 
```c++
Matrix<int>* utility(int num, Matrix<int> *matrix)
{
    List<int> *listInOrder = new List<int>();
    List<int> *listNotOrder = new List<int>();
    bool listUsed[num];
    vector <int> listDividers;

    for(int x = 1; x <= num; x++)
    {
        if(num % x == 0)
        {
            listDividers.push_back(x);
        }
    }

    int x = 0;
    while(x < listNotOrder->getSize())
    {
        for(int i = 0; i < matrix->getRows(); i++){
            for(int j = 0; j < matrix->getCols(); j++){
                MatrixNode<int>* node = matrix->getNodePos(i,j);
                node->setData(listNotOrder->getDataPos(x));
                x++;
            }
        }
    }
    return matrix;
}
...
```
### Algoritmo para leer una matriz de una imagen y desplegarla en pantalla
Se desarrollo un algoritmo que recibiera una matriz y desplagara en pantalla dicha matriz con la imagen establecida por el usuario. Dicho algoritmo se encarga de leer las posiciones de las piezas de la imagen y desplegarlas en su orden dado por la matriz, en la matriz visible de imagenes (interfaz grafica).
```c++
void loadPuzzle(Matrix<int>* matrix)
{
    //Clear the previous tempMap and map
    tempMap.clear();
    puzzleMap.clear();

    //Travel the matrix
    for(int i = 0; i < matrix->getRows(); i++)
    {
        for(int j = 0; j < matrix->getCols(); j++)
        {
            MatrixNode<int>* node = matrix->getNodePos(i,j);
            tempMap.push_back(node->getData());
        }
        puzzleMap.push_back(tempMap);
        tempMap.clear();
    }
}

for (int i = 0; i < puzzleMap.size(); i++) {
    for (int j = 0; j < puzzleMap[i].size(); j++) {
         sf::Vector2f positionMap = sf::Vector2f(j * row, i * col);
         sf::Vector2f rect = sf::Vector2f(row, col);
         sf::Vector2f positionRect = listPosImages->getDataPos(puzzleMap[i][j]);
         Piece *p = new Piece(positionMap, puzzleTexture, rect, positionRect);
         window.draw(p->piece);
    }
}
...
```
