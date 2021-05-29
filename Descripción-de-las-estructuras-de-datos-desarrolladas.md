## Vectores
Se hace uso de la estructura predefenida en c++ llamada vector para almacenar valores bajo una misma variable y realizar operaciones con esta, en un vector todos los valores almacenados deben ser del mismo tipo. Ejemplo:

``` c++
#include <vector>

vector <int> listDividers;
```

En donde se almacenaban y accesaban todos las variables necesarias para poder armar la matriz de la imagen en el Genetic Puzzle, poder aleatorizar la piezas de la matriz y que la imagen quedara distorsionada para poder aplicar el algoritmo genetico y organizar las piezas.

## Lista doblemente enlazada
Se crea una estructura de datos de una lista doblemente enlazada para guardar las informaciones de las diferentes generaciones en nodos  y poder avanzar y retroceder en dicha lista.

``` c++
template <class T>
class List
{
public:
    List();
    ~List();


    void addData(T);
    void delAll();
    void delData(T);
    void print();

    int getSize();
    T getDataPos(int);
    Node<T>* getHead();

private:
    Node<T> *head;
    int numNodes;
};

template <class T>
class Node
{
public:
    Node();
    Node(T);
    ~Node();

    Node *next;

    T data;

    void delAll();
    void print();
};

```

## Matrices


