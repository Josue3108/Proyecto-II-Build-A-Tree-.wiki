

# **Estructuras de Datos desarrolladas.** 
## Árbol binario
Consiste en una estructura de Datos jerarquica cuya característica principal es que que cada nodo poseer indexados otros dos y right  uno left.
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
### Árbol binario de búsqueda

La clase utilizada para modelar esta estructura contiene únicamente un atributo: la raíz. Este es de tipo NodeTree, el cual es el nodo a utilizar para todas las estructuras de datos que se desarrollaron el el proyecto. Los métodos de esta estructura son el getter y el setter para la raíz y el método insertar. El método insertar, al ser un árbol binario de búsqueda, se desplaza hacia el nodo izquierdo de la raíz, si esta es mayor al nodo a insertar, hacia el nodo derecho de la raíz si ésta es menor al nodo a insertar, o termina la inserción sin realizar ningún cambio si el nodo es igual a la raíz. Esto se repite por todos los subárboles hasta llegar a que el nodo a comparar sea un nodo hoja, en el cual se insertará a la derecha si es mayor a éste o a la izquierda si es menor a éste. 

#### Método para buscar un nodo
`

        public NodeTree<T> getNode(T data){
            return getNodeaux(this.root,data);
        }
    
        private NodeTree<T> getNodeaux (NodeTree<T> node, T data){
            if(node.getData().equals(data)){
                return node;
            }
            else if( Integer.valueOf(String.valueOf(data))<Integer.valueOf(String.valueOf(node.getData())) ){
                getNodeaux ( node.getLeft(), data);
            }
    
            else if( Integer.valueOf(String.valueOf(data))>Integer.valueOf(String.valueOf(node.getData())) ){
                getNodeaux( node.getRight(),data);
            }
            else{
                System.out.print("El nodo no se encuentra");
    
            }return null;
        }


`































### Arbol Binario
Creamos un Árbol binario 

### Árbol AVL


### Árbol Splay
Este se utiliza para guardar  Este al igual cuenta con los métodos básicos, como Insertar y delete, pero ademas de esos cuenta con sus métodos para su rotación, Zig, Zig-Zag y Zig-Zig.
