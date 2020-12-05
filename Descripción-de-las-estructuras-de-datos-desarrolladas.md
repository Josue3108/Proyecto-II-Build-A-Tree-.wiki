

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


#### **En el  proyecto se utiliza:**
Para brindar puntos a los jugadores según la profundidad que lleguen a armar de dicho árbol. 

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

### Árbol AVL

El Árbol AVL es un Árbol Binario de búsqueda con la diferencia de tener un factor de balanceo en cada nodo que es determinado por la profundidad de su sub-árbol izquierdo menos su sub-árbol derecho, si el factor  está no es [-1,0,1] este hace una serie de permutaciones para arreglarlo.


#### **En el  proyecto se utiliza:**
Para brindar puntos a los jugadores según la cantidad de elementos  que agreguen armando dicho árbol. 

#### Metodo insertar

`
 Node insert(Node node, int key) { 
  
        /* 1.  Perform the normal BST insertion */
        if (node == null) 
            return (new Node(key)); 
  
        if (key < node.key) 
            node.left = insert(node.left, key); 
        else if (key > node.key) 
            node.right = insert(node.right, key); 
        else // Duplicate keys not allowed 
            return node; 
  
        /* 2. Update height of this ancestor node */
        node.height = 1 + max(height(node.left), 
                              height(node.right)); 
  
        /* 3. Get the balance factor of this ancestor 
              node to check whether this node became 
              unbalanced */
        int balance = getBalance(node); 
  
        // If this node becomes unbalanced, then there 
        // are 4 cases Left Left Case 
        if (balance > 1 && key < node.left.key) 
            return rightRotate(node); 
  
        // Right Right Case 
        if (balance < -1 && key > node.right.key) 
            return leftRotate(node); 
  
        // Left Right Case 
        if (balance > 1 && key > node.left.key) { 
            node.left = leftRotate(node.left); 
            return rightRotate(node); 
        } 
  
        // Right Left Case 
        if (balance < -1 && key < node.right.key) { 
            node.right = rightRotate(node.right); 
            return leftRotate(node); 
        } 
  
        /* return the (unchanged) node pointer */
        return node; 
    } 




`






### Árbol Splay
Este se utiliza para guardar  Este al igual cuenta con los métodos básicos, como Insertar y delete, pero ademas de esos cuenta con sus métodos para su rotación, Zig, Zig-Zag y Zig-Zig, que le permite ubicar el último nodo visitado en la sima del árbol(inclusive cuando el último visitado es el ultimo que se elimina).

#### **En el  proyecto se utiliza:**
Para brindar puntos a los jugadores según la cantidad de elementos  que agreguen armando dicho árbol. 

#### Metodo delete árbol Splay
`
  public void remove(Key key) {
        if (root == null) return; // empty tree
        
        root = splay(root, key);

        int cmp = key.compareTo(root.key);
        
        if (cmp == 0) {
            if (root.left == null) {
                root = root.right;
            } 
            else {
                Node x = root.right;
                root = root.left;
                splay(root, key);
                root.right = x;
            }
        }

        // else: it wasn't in the tree to remove
    }
    
    

    private Node splay(Node h, Key key) {
        if (h == null) return null;

        int cmp1 = key.compareTo(h.key);

        if (cmp1 < 0) {
            // key not in tree, so we're done
            if (h.left == null) {
                return h;
            }
            int cmp2 = key.compareTo(h.left.key);
            if (cmp2 < 0) {
                h.left.left = splay(h.left.left, key);
                h = rotateRight(h);
            }
            else if (cmp2 > 0) {
                h.left.right = splay(h.left.right, key);
                if (h.left.right != null)
                    h.left = rotateLeft(h.left);
            }
            
            if (h.left == null) return h;
            else                return rotateRight(h);
        }

        else if (cmp1 > 0) { 
            // key not in tree, so we're done
            if (h.right == null) {
                return h;
            }

            int cmp2 = key.compareTo(h.right.key);
            if (cmp2 < 0) {
                h.right.left  = splay(h.right.left, key);
                if (h.right.left != null)
                    h.right = rotateRight(h.right);
            }
            else if (cmp2 > 0) {
                h.right.right = splay(h.right.right, key);
                h = rotateLeft(h);
            }
            
            if (h.right == null) return h;
            else                 return rotateLeft(h);
        }

        else return h;
    }

`


### Árbol  B

Los árboles-B son árboles de búsqueda de m ramas, y cada nodo puede almacenar un máximo de m-1 claves.
Las características que debe cumplir un árbol-B son:
Un parámetro muy importante en los árboles-B es el ORDEN (m). El orden de un árbol-B es el número máximo de ramas que pueden partir de un nodo.
Si de un nodo de un árbol-b parten n ramas, ese nodo contendrá n-1 claves.
El árbol está ordenado.
Todos los nodos terminales, (nodos hoja), están en el mismo nivel.
Todos los nodos intermedios, excepto el raiz, deben tener entre m/2 y m ramas no nulas.
El máximo número de claves por nodo es m-1.
El mínimo número de claves por nodo es (m/2)-1.
La profundidad (h) es el número máximo de consultas para encontrar una clave.

#### **En el  proyecto se utiliza:**
Para brindar puntos a los jugadores según los niveles que lleguen a armar en  dicho árbol. 

#### Nodo árbol B


`

    class BTreeNode {
    int[] keys; // An array of keys
    int t; // Minimum degree (defines the range for number of keys)
    BTreeNode[] C; // An array of child pointers
    int n; // Current number of keys
    boolean leaf; // Is true when node is leaf. Otherwise false
 
    // Constructor
    BTreeNode(int t, boolean leaf) {
        this.t = t;
        this.leaf = leaf;
        this.keys = new int[2 * t - 1];
        this.C = new BTreeNode[2 * t];
        this.n = 0;
    }
 
    // A function to traverse all nodes in a subtree rooted with this node
    public void traverse() {
 
        // There are n keys and n+1 children, travers through n keys
        // and first n children
        int i = 0;
        for (i = 0; i < this.n; i++) {
 
            // If this is not leaf, then before printing key[i],
            // traverse the subtree rooted with child C[i].
            if (this.leaf == false) {
                C[i].traverse();
            }
            System.out.print(keys[i] + " ");
        }
 
        // Print the subtree rooted with last child
        if (leaf == false)
            C[i].traverse();
    }
 
    // A function to search a key in the subtree rooted with this node.
    BTreeNode search(int k) { // returns NULL if k is not present.
 
        // Find the first key greater than or equal to k
        int i = 0;
        while (i < n && k > keys[i])
            i++;
 
        // If the found key is equal to k, return this node
        if (keys[i] == k)
            return this;
 
        // If the key is not found here and this is a leaf node
        if (leaf == true)
            return null;
 
        // Go to the appropriate child
        return C[i].search(k);
 
    }
}


`



