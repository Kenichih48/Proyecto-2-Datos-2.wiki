## Algoritmo de Pathfinding A*
## Algoritmo de Backtracking
## Algoritmo Genetico
Se desarrollo un algoritmo genetico que se encargara de recibir una matriz de una imagen desordenada y por medio de mutaciones y cruces el algoritmo es capaz de elegir las mejores mutaciones y cruces en una generacion para poder ordenar la imagen a la imagen original.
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
```
### Algoritmo para partir y desordenar la imagen del Genetic Puzzle
```c++
Matrix<int>* utility(int num, Matrix<int> *matrix)
{
    List<int> *listInOrder = new List<int>();
    List<int> *listNotOrder = new List<int>();
    bool listUsed[num];
    vector <int> listDividers;

    for(int i = 0; i < num; i++)
    {
        listUsed[i] = false;
    }

    for(int i = 0; i < num; i++)
        listInOrder->addData(i);

    int index = 0;
    for(int i = 0; i < num; i++)
    {
        do{
            index = (rand() % num);
        }
        while(listUsed[index]);
        listNotOrder->addData(listInOrder->getDataPos(index));
        listUsed[index] = true;
    }

    for(int x = 1; x <= num; x++)
    {
        if(num % x == 0)
        {
            listDividers.push_back(x);
        }
    }

    int middle = listDividers[(listDividers.size() - 1) / 2];
    int higher;
    higher = num / middle;
    matrix = new Matrix<int>(higher, middle);

    for(int i = 0; i < matrix->getRows(); ++i)
    {
        for(int j = 0; j < matrix->getCols(); ++j)
        {
            MatrixNode<int>* node = matrix->getNodePos(i,j);
            node->setData(0);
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
```
### Algoritmo para leer una matriz de una imagen y desplegarla en pantalla
