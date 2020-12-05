
## Árbol binario

### Nodo:
`


    public class NodeTree<T>  {
    private T Data;
    private NodeTree right;
    private NodeTree left;
    private int heigh;


    

    public NodeTree(T Data) {
        this.Data = Data;
    }

    public NodeTree(T Data,int Balance) {
        this.Data = Data;
        this.heigh = heigh;
    }
`


`
    public void setNode(T data){
        NodeTree node = new NodeTree<>(data);
        setNode(node);

    }

    private void getNode(NodeTree<T> node){
        if (this.root == null){
            this.root = node;
        }else{
            NodeTree<T> subroot = this.root;
            NodeTree<T> actual = this.root;
            while(actual != null) {
                if (   Integer.valueOf(String.valueOf(node.getData()))<Integer.valueOf(String.valueOf(actual.getData()))   ) {
                    subroot = actual;
                    actual = actual.getLeft();
                } else if (Integer.valueOf(String.valueOf(node.getData()))>Integer.valueOf(String.valueOf(actual.getData())) ) {
                    subroot = actual;
                    actual = actual.getRight();
                } else {
                    System.out.print("El dato ya se encuantra en el árbol");
                    return;
                }
            }
            if (   Integer.valueOf(String.valueOf(node.getData()))<Integer.valueOf(String.valueOf(actual.getData()))   ) {
                subroot.setLeft(node);
            } else if (Integer.valueOf(String.valueOf(node.getData()))>Integer.valueOf(String.valueOf(actual.getData())) ) {
                subroot.setRight(node);
            }

        }

    }

`




























### Árbol binario de búsqueda

La clase utilizada para modelar esta estructura contiene únicamente un atributo: la raíz. Este es de tipo NodeTree, el cual es el nodo a utilizar para todas las estructuras de datos que se desarrollaron el el proyecto. Los métodos de esta estructura son el getter y el setter para la raíz y el método insertar. El método insertar, al ser un árbol binario de búsqueda, se desplaza hacia el nodo izquierdo de la raíz, si esta es mayor al nodo a insertar, hacia el nodo derecho de la raíz si ésta es menor al nodo a insertar, o termina la inserción sin realizar ningún cambio si el nodo es igual a la raíz. Esto se repite por todos los subárboles hasta llegar a que el nodo a comparar sea un nodo hoja, en el cual se insertará a la derecha si es mayor a éste o a la izquierda si es menor a éste. 

## **Estructuras de Datos desarrolladas.** 

### Arbol Binario
Creamos un Árbol binario 

### Árbol AVL


### Árbol Splay
Este se utiliza para guardar  Este al igual cuenta con los métodos básicos, como Insertar y delete, pero ademas de esos cuenta con sus métodos para su rotación, Zig, Zig-Zag y Zig-Zig.
