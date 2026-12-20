# <h1 align="center">Modul 13 MULTI LINKED LIST</h1>
<p align="center">Gilang Haryo Yudianto- 109082500021</p>

### A. Pengenalan Dasar Graph

Secara harfiah, **Graph** merupakan himpunan tidak kosong yang terdiri dari simpul (*node* / *vertex*) dan garis penghubung (*edge*) yang merepresentasikan relasi antar entitas. Contoh paling sederhana di lingkungan kampus adalah hubungan antara tempat kos dan Common Lab, di mana kedua lokasi berperan sebagai *vertex* dan jalan penghubungnya berperan sebagai *edge*.

Dalam praktikum struktur data, penggunaan graph berbasis multilist (list dinamis) dipilih agar struktur dapat menyesuaikan jumlah simpul dan sisi secara fleksibel tanpa bergantung pada ukuran tetap.

---

### B. Karakteristik dan Representasi Graph

Agar struktur graph dapat diolah dengan tepat dalam program, terdapat beberapa karakteristik dan cara penyajian utama:

* **Ketetanggaan (*Adjacency*) dan Bobot:** Dua simpul dikatakan bertetangga jika terhubung langsung oleh satu *edge*, dan pada kasus tertentu *edge* dapat membawa bobot seperti jarak antar kota atau biaya transportasi.
* **Representasi Dinamis (*Multi Linked List*):** Simpul disimpan dalam list utama (`ElmNode` / `Graph`) sementara sisi-sisinya direpresentasikan sebagai list tetangga (`ElmEdge` melalui `firstEdge`).

Secara algoritmis, pemilihan representasi memiliki implikasi yang jelas:

* **Kelebihan:** Representasi multilist bersifat dinamis sehingga memudahkan penambahan atau penghapusan simpul dan sisi dibanding matriks statis.
* **Kekurangan:** Manajemen pointer antar simpul dan *edge* lebih rumit serta memerlukan kehati-hatian saat memutus relasi atau mendealokasikan memori.

---

### C. Jenis-Jenis Graph

Berdasarkan arah panah pada sisi penghubungnya, materi ini menyoroti dua jenis utama:

* **Graph Berarah (*Directed Graph*):** Setiap *edge* memiliki arah dari simpul asal ke simpul tujuan; keterhubungan A ke B tidak otomatis berarti B terhubung ke A.
* **Graph Tidak Berarah (*Undirected Graph*):** Setiap *edge* menghubungkan dua simpul tanpa arah tertentu, sehingga relasi ketetanggaannya bersifat dua arah.

---

### D. Representasi & Primitif ADT Graph

Pada header `GRAPH_H_INCLUDE` yang disajikan di modul, struktur graph disusun dari beberapa komponen inti:

* **Simpul (`ElmNode`):** Menyimpan nilai `info`, status penelusuran (`Visited`), jumlah *predecessor* (`Pred` pada konteks *topological sort*), pointer sisi pertama (`firstEdge`), dan pointer ke simpul berikutnya (`Next`).
* **Sisi (`ElmEdge`):** Menyimpan pointer ke simpul tujuan (`Node`) dan pointer ke sisi berikutnya (`Next`).
* **Header Graph (`Graph`):** Menyimpan pointer awal `First` menuju daftar simpul.
* **Operasi / Primitif:** Mencakup alokasi simpul dan sisi (`AllocateNode`, `AllocateEdge`), pembuatan dan manipulasi (`CreateGraph`, `InsertNode`, `DeleteNode`, `ConnectNode`, `DisconnectNode`), pencarian (`FindNode`, `FindEdge`), pencetakan (`PrintInfoGraph`), serta pengurutan topologis (`PrintTopologicalSort`).

---

### E. Topological Sort pada DAG

**Topological Sort** adalah pengurutan linear dari elemen-elemen yang memiliki urutan parsial (direpresentasikan sebagai *directed acyclic graph* / DAG) sehingga setiap prasyarat $X < Y$ muncul sebelum elemen yang bergantung padanya. Contoh nyatanya meliputi urutan mata kuliah prasyarat, tahapan proyek (fondasi sebelum dinding), urutan deklarasi prosedur, serta urutan pembuatan tabel basis data yang saling bereferensi.

* **Prinsip Pengurutan:** Berulang kali memilih simpul yang tidak memiliki *predecessor* (jumlah *predecessor* = 0), memasukkannya ke list hasil, lalu menghapusnya dari himpunan sisa hingga kosong; jika tidak ada simpul tanpa *predecessor* padahal himpunan belum habis, berarti terjadi *cycle* (*looping*).
* **Solusi I (*Leader & Trailer Multilist*):** Menggunakan list horizontal *Leader* (menyimpan identitas, banyaknya *predecessor*, dan *head-tail* terurut *key*) serta list vertikal *Trailer* (menyimpan alamat *successor* via `InsertFirst`), lalu melakukan *topological sort* dengan mencari *Leader* ber-*predecessor* 0.
* **Solusi II (Pendekatan Fungsional dengan List Linear):** Merepresentasikan pasangan `<Precc, Succ>` pada list linear; jika `Precc` masih punya *predecessor*, elemen dipindahkan ke akhir tanpa dealokasi, sedangkan jika siap, `X` di-*output*-kan dan `Y` dicek kemunculannya pada sisa list sebelum diputuskan apakah ikut di-*output*-kan.

---

### F. Penelusuran (*Traversal*) Graph

Penelusuran digunakan untuk mengunjungi simpul-simpul graph secara sistematis sesuai aturan algoritma:

* **Breadth-First Search (BFS):** Mengunjungi simpul mulai (*depth* 0), lalu merambah ke *depth* 1, 2, dan seterusnya dari kiri ke kanan menggunakan antrean (*Queue*) dengan pengecekan `isVisited` sebelum *enqueue* (contoh urutan pada slide: `A B C D E F G H`).
* **Depth-First Search (DFS):** Mengunjungi simpul awal lalu menelusuri secara rekursif/mendalam ke *subtree* atau tetangga simpul tersebut sebelum kembali ke cabang berikutnya.
## Guided 

### 1. File graph.h

```C++
 #ifndef GRAPH_H
#define GRAPH_H
#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode
{
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge
{
    adrNode Node;
    adrEdge Next;
};

struct Graph
{
    adrNode First;
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph data);
adrEdge AlokasiEdge(adrNode nodeTujuan);
void InsertNode(Graph &G, infoGraph data);
adrNode FindNode(Graph G, infoGraph data);
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2);
void DisconnectNode(adrNode Node1, adrNode Node2);
void DeleteNode(Graph &G, infoGraph X);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph &G);
void PrintBFS(Graph G, infoGraph StartInfo);
void PrintDFS(Graph G, infoGraph StartInfo);

#endif

```

### 2. File graph.cpp

```C++
#include "graph.h"
#include <iostream>
#include <queue> //library queue untuk BFS
#include <stack> //library stack untuk DFS

using namespace std;

// prosedur untuk mengeset first dari graph sebagai NULL
void CreateGraph(Graph &G)
{
    G.First = NULL;
}

// alokasi Node baru
adrNode AlokasiNode(infoGraph data)
{
    adrNode nodeBaru = new ElmNode;
    nodeBaru->info = data;
    nodeBaru->visited = 0; // isinya 0/1
    nodeBaru->firstEdge = NULL;
    nodeBaru->Next = NULL;
    return nodeBaru;
}

// alokasi Edge baru
adrEdge AlokasiEdge(adrNode nodeTujuan)
{
    adrEdge edgeBaru = new ElmEdge;
    edgeBaru->Node = nodeTujuan;
    edgeBaru->Next = NULL;
    return edgeBaru;
}

// Menambahkan Node ke dalam Graph
void InsertNode(Graph &G, infoGraph data)
{
    adrNode nodeBaru = AlokasiNode(data);
    if (G.First == NULL)
    {
        G.First = nodeBaru;
    }
    else
    {
        // konsepnya insert last
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != NULL)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeBaru;
    }
}

// function untuk mencari alamat Node berdasarkan infonya
adrNode FindNode(Graph G, infoGraph data)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        if (nodeBantu->info == data)
        {
            return nodeBantu;
        }
        nodeBantu = nodeBantu->Next;
    }
    return NULL;
}

// prosedur untuk menghubungkan dua Node (Undirected Graph)
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2)
{
    adrNode node1 = FindNode(G, info1);
    adrNode node2 = FindNode(G, info2);

    if (node1 != NULL && node2 != NULL)
    {
        // Hubungkan node1 ke node2
        adrEdge Edge1 = AlokasiEdge(node2);
        Edge1->Next = node1->firstEdge; // Insert First pada list edge
        node1->firstEdge = Edge1;

        // Hubungkan node2 ke node1 (Karena Undirected/Bolak-balik)
        adrEdge Edge2 = AlokasiEdge(node1);
        Edge2->Next = node2->firstEdge;
        node2->firstEdge = Edge2;
    }
    else
    {
        cout << "Node tidak ditemukan!" << endl;
    }
}

// prosedur untuk memutuskan hubungan dua node
void DisconnectNode(adrNode node1, adrNode node2)
{
    if (node1 != NULL && node2 != NULL)
    {
        adrEdge edgeBantu = node1->firstEdge;
        adrEdge PrevE = NULL;

        // Cari edge yang mengarah ke node2 di dalam list milik node1
        while (edgeBantu != NULL && edgeBantu->Node != node2)
        {
            PrevE = edgeBantu;
            edgeBantu = edgeBantu->Next;
        }

        if (edgeBantu != NULL)
        { // jika Edge ditemukan
            if (PrevE == NULL)
            {
                // Hapus edge pertama
                node1->firstEdge = edgeBantu->Next;
            }
            else
            {
                // Hapus edge di tengah/akhir
                PrevE->Next = edgeBantu->Next;
            }
            delete edgeBantu;
        }
    }
}

// prosedur untuk menghapus Node X beserta semua edge yang berhubungan dengannya
void DeleteNode(Graph &G, infoGraph X)
{
    // 1. Cari Node yang akan dihapus (nodeHapus)
    adrNode nodeHapus = FindNode(G, X);
    if (nodeHapus == NULL)
    {
        cout << "Node tidak ditemukan." << endl;
        return;
    }

    // 2. Hapus semua Edge yang MENGARAH ke nodeHapus (Incoming Edges)
    // cek setiap node di graph, apakah punya edge ke nodeHapus
    adrNode nodeLainnya = G.First;
    while (nodeLainnya != NULL)
    {
        DisconnectNode(nodeLainnya, nodeHapus); // putus hubungan nodeLainnya ke nodeHapus
        nodeLainnya = nodeLainnya->Next;
    }

    // 3. Hapus semua Edge yang KELUAR dari nodeHapus (Outgoing Edges)
    // Deallokasi list edge milik nodeHapus
    adrEdge edgeBantu = nodeHapus->firstEdge;
    while (edgeBantu != NULL)
    {
        adrEdge tempE = edgeBantu;
        edgeBantu = edgeBantu->Next;
        delete tempE;
    }
    nodeHapus->firstEdge = NULL;

    // 4. Hapus nodeHapus dari List Utama Graph
    if (G.First == nodeHapus)
    {
        // jika nodeHapus di awal
        G.First = nodeHapus->Next;
    }
    else
    {
        // jika nodeHapus di tengah/akhir
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != nodeHapus)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeHapus->Next;
    }

    // 5. delete nodeHapus
    delete nodeHapus;
}

// Menampilkan isi Graph (Adjacency List)
void PrintInfoGraph(Graph G)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        cout << "Node " << nodeBantu->info << " terhubung ke: ";
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            cout << edgeBantu->Node->info << " "; // Akses info dari node tujuan
            edgeBantu = edgeBantu->Next;
        }
        cout << endl;
        nodeBantu = nodeBantu->Next;
    }
}

// Reset status visited sebelum traversal
void ResetVisited(Graph &G)
{
    adrNode nodeReset = G.First;
    while (nodeReset != NULL)
    {
        nodeReset->visited = 0;
        nodeReset = nodeReset->Next;
    }
}

// traversal Breadth First Search / BFS (Menggunakan Queue)
void PrintBFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    queue<adrNode> Qyu;

    // Enqueue start
    Qyu.push(StartNode);
    StartNode->visited = 1;

    cout << "BFS Traversal: ";
    while (!Qyu.empty())
    {
        adrNode nodeBantu = Qyu.front();
        Qyu.pop();
        cout << nodeBantu->info << " - ";

        // Cek semua tetangga atau edge nya
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            if (edgeBantu->Node->visited == 0)
            {
                edgeBantu->Node->visited = 1;
                Qyu.push(edgeBantu->Node);
            }
            edgeBantu = edgeBantu->Next;
        }
    }
    cout << endl;
}

// Traversal Depth First Search / DFS (Menggunakan Stack)
void PrintDFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    stack<adrNode> Stak;

    Stak.push(StartNode);

    cout << "DFS Traversal: ";
    while (!Stak.empty())
    {
        adrNode nodeBantu = Stak.top();
        Stak.pop();

        if (nodeBantu->visited == 0)
        {
            nodeBantu->visited = 1;
            cout << nodeBantu->info << " - ";

            // masukkan tetangga ke stack
            adrEdge edgeBantu = nodeBantu->firstEdge;
            while (edgeBantu != NULL)
            {
                if (edgeBantu->Node->visited == 0)
                {
                    Stak.push(edgeBantu->Node);
                }
                edgeBantu = edgeBantu->Next;
            }
        }
    }
    cout << endl;
}
```

### 3. File main.cpp

```C++
#include "graph.h"
#include <iostream>
#include <queue>
#include <stack>
using namespace std;

int main()
{
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');

    // Hubungkan antar node
    ConnectNode(G, 'A', 'B');
    ConnectNode(G, 'A', 'D');
    ConnectNode(G, 'B', 'C');
    ConnectNode(G, 'D', 'C');
    ConnectNode(G, 'B', 'E');
    ConnectNode(G, 'C', 'E');
    ConnectNode(G, 'C', 'F');
    ConnectNode(G, 'E', 'F');

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ==" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    cout << endl;

    cout << "=== HAPUS NODE E ===" << endl;
    DeleteNode(G, 'E');
    if (FindNode(G, 'E') == NULL)
    {
        cout << "Node E berhasil terhapus" << endl;
    }
    else
    {
        cout << "Node E tidak berhasil terhapus" << endl;
    }
    cout << endl;

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ===" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    return 0;
}
```
Ketiga file kode tersebut menyusun implementasi ADT Undirected Graph berbasis adjacency list atau multilist dinamis menggunakan bahasa C++. Berkas graph.h mendefinisikan struktur data utama (ElmNode, ElmEdge, dan Graph) beserta prototipe fungsinya, sedangkan graph.cpp berisi realisasi operasi dasar mulai dari inisialisasi dan penambahan simpul (CreateGraph, AlokasiNode, AlokasiEdge, InsertNode, FindNode), penyambungan dua arah melalui ConnectNode dengan metode insert first pada list sisi, hingga penghapusan relasi serta simpul secara aman lewat DisconnectNode dan DeleteNode. Selain pengelolaan struktur, graph.cpp menyediakan algoritma penelusuran melebar PrintBFS memanfaatkan std::queue dan penelusuran mendalam PrintDFS berbasis std::stack, didukung fungsi ResetVisited(Graph &G) untuk memastikan status kunjungan direset langsung pada graf utama.

Sementara itu, file main.cpp berperan sebagai penguji program dengan membangun graf tak berarah beranggotakan simpul A sampai F yang terhubung oleh delapan sisi, lalu menampilkan daftar ketetanggaannya (PrintInfoGraph) beserta urutan jelajah PrintBFS dan PrintDFS dari simpul A. Pengujian dilanjutkan dengan memanggil DeleteNode(G, 'E') untuk menghapus simpul E beserta seluruh sisi yang terhubung dengannya, mengecek hasil penghapusan melalui kondisi FindNode(G, 'E') == NULL, dan mencetak kembali struktur graf serta traversal terbaru. Sebagai catatan teknis, parameter Graph G pada PrintBFS dan PrintDFS dilewatkan secara by-value, sehingga pemanggilan ResetVisited(G) di dalamnya hanya mengubah salinan lokal objek graf dan tidak memengaruhi struktur asli di main, meski secara fungsional hasil penelusurannya tetap berjalan normal.

## Unguided 

### 1.  Buatlah ADT Graph tidak berarah file “graph.h”


### graph.h
```C++
#ifndef GRAPH_H_INCLUDED
#define GRAPH_H_INCLUDED

#include <iostream>
using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
void InsertNode(Graph &G, infoGraph X);
void ConnectNode(adrNode N1, adrNode N2);
void PrintInfoGraph(Graph G);
adrNode FindNode(Graph G, infoGraph X);

#endif
```

### graph.cpp 
```C++
#include "graph.h"

void CreateGraph(Graph &G) {
    G.first = NULL;
}

void InsertNode(Graph &G, infoGraph X) {
    adrNode nodeBaru = new ElmNode;
    nodeBaru->info = X;
    nodeBaru->visited = 0;
    nodeBaru->firstEdge = NULL;
    nodeBaru->Next = NULL;

    if (G.first == NULL) {
        G.first = nodeBaru;
    } else {
        adrNode P = G.first;
        while (P->Next != NULL) {
            P = P->Next;
        }
        P->Next = nodeBaru;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode P = G.first;
    while (P != NULL) {
        if (P->info == X) {
            return P;
        }
        P = P->Next;
    }
    return NULL;
}

void ConnectNode(adrNode N1, adrNode N2) {
    if (N1 != NULL && N2 != NULL) { 
        adrEdge edge1 = new ElmEdge;
        edge1->Node = N2;
        edge1->Next = N1->firstEdge;
        N1->firstEdge = edge1;
 
        adrEdge edge2 = new ElmEdge;
        edge2->Node = N1;
        edge2->Next = N2->firstEdge;
        N2->firstEdge = edge2;
    }
}

void PrintInfoGraph(Graph G) {
    adrNode P = G.first;
    while (P != NULL) {
        cout << "Node " << P->info << " terhubung ke: ";
        adrEdge E = P->firstEdge;
        while (E != NULL) {
            cout << E->Node->info << " ";
            E = E->Next;
        }
        cout << endl;
        P = P->Next;
    }
}
```


### main.cpp 
```C++
#include "graph.h"

int main() {
    Graph G;
    CreateGraph(G);
 
    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');
    InsertNode(G, 'G');
    InsertNode(G, 'H');
 
    adrNode A = FindNode(G, 'A');
    adrNode B = FindNode(G, 'B');
    adrNode C = FindNode(G, 'C');
    adrNode D = FindNode(G, 'D');
    adrNode E = FindNode(G, 'E');
    adrNode F = FindNode(G, 'F');
    adrNode Gnode = FindNode(G, 'G');
    adrNode H = FindNode(G, 'H');
 
    ConnectNode(A, B);
    ConnectNode(A, C);
    ConnectNode(B, D);
    ConnectNode(B, E);
    ConnectNode(C, F);
    ConnectNode(C, Gnode);
    ConnectNode(D, H);
    ConnectNode(E, H);
    ConnectNode(F, H);
    ConnectNode(Gnode, H);

    PrintInfoGraph(G);

    return 0;
}
```
### Output Unguided 1 :

##### Output 1
![Output 1](https://github.com/Cupa0ng/109082500021_Gilang-Haryo-Yudianto_Pertemuan14-Graph/blob/main/OutputNomor1/OutputNomor1.png)

Ketiga berkas program tersebut merealisasikan ADT Graph tak berarah berbasis multilist (adjacency list) mengikuti rancangan pada graph.h, yang memuat definisi tipe infoGraph (char), struktur simpul ElmNode (info, visited, firstEdge, Next), struktur sisi ElmEdge (Node tujuan dan Next), serta Graph dengan penunjuk awal first. Pada berkas graph.cpp, fungsi CreateGraph bertugas menyiapkan graf kosong, InsertNode menyisipkan simpul baru di bagian akhir daftar utama (insert last), dan fungsi FindNode menelusuri alamat simpul berdasarkan nilai info-nya untuk kebutuhan penyambungan. Mengingat sifat graf yang tak berarah, prosedur ConnectNode(N1, N2) mengalokasikan dua ElmEdge sekaligus untuk mengaitkan N1 ke N2 serta N2 ke N1 menggunakan mekanisme insert first, sedangkan PrintInfoGraph menampilkan seluruh daftar ketetanggaan yang terbentuk.

Di sisi lain, main.cpp merekonstruksi model graf sesuai Gambar 14-14 dengan menambahkan delapan simpul (A sampai H) ke dalam struktur graf. Program kemudian mengambil referensi pointer tiap simpul lewat FindNode dan merangkai seluruh koneksinya secara bertahap: simpul A dihubungkan ke B dan C, B ke D dan E, C ke F dan G, serta simpul D, E, F, dan G masing-masing disambungkan menuju simpul H. Sebagai penutup eksekusi, PrintInfoGraph(G) dijalankan untuk memvisualisasikan relasi ketetanggaan dua arah dari setiap simpul pada layar keluaran.


### 2. Buatlah prosedur untuk menampilkanhasil penelusuran DFS.

### graph.h
```C++
#ifndef GRAPH_H_INCLUDED
#define GRAPH_H_INCLUDED

#include <iostream>
using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
void InsertNode(Graph &G, infoGraph X);
void ConnectNode(adrNode N1, adrNode N2);
void PrintInfoGraph(Graph G);
adrNode FindNode(Graph G, infoGraph X);
void ResetVisited(Graph &G);
void PrintDFS(Graph G, adrNode N);

#endif
```

### graph.cpp
```C++
#include "graph.h"

void CreateGraph(Graph &G) {
    G.first = NULL;
}

void InsertNode(Graph &G, infoGraph X) {
    adrNode nodeBaru = new ElmNode;
    nodeBaru->info = X;
    nodeBaru->visited = 0;
    nodeBaru->firstEdge = NULL;
    nodeBaru->Next = NULL;

    if (G.first == NULL) {
        G.first = nodeBaru;
    } else {
        adrNode P = G.first;
        while (P->Next != NULL) {
            P = P->Next;
        }
        P->Next = nodeBaru;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode P = G.first;
    while (P != NULL) {
        if (P->info == X) {
            return P;
        }
        P = P->Next;
    }
    return NULL;
}

void ConnectNode(adrNode N1, adrNode N2) {
    if (N1 != NULL && N2 != NULL) {
        adrEdge edge1 = new ElmEdge;
        edge1->Node = N2;
        edge1->Next = N1->firstEdge;
        N1->firstEdge = edge1;

        adrEdge edge2 = new ElmEdge;
        edge2->Node = N1;
        edge2->Next = N2->firstEdge;
        N2->firstEdge = edge2;
    }
}

void PrintInfoGraph(Graph G) {
    adrNode P = G.first;
    while (P != NULL) {
        cout << "Node " << P->info << " terhubung ke: ";
        adrEdge E = P->firstEdge;
        while (E != NULL) {
            cout << E->Node->info << " ";
            E = E->Next;
        }
        cout << endl;
        P = P->Next;
    }
}

void ResetVisited(Graph &G) {
    adrNode P = G.first;
    while (P != NULL) {
        P->visited = 0;
        P = P->Next;
    }
}

void PrintDFS(Graph G, adrNode N) {
    if (N == NULL || N->visited == 1) {
        return;
    }

    N->visited = 1;
    cout << N->info << " ";

    adrEdge E = N->firstEdge;
    while (E != NULL) {
        if (E->Node->visited == 0) {
            PrintDFS(G, E->Node);
        }
        E = E->Next;
    }
}
```


### main.cpp 
```C++
#include "graph.h"

int main() {
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');
    InsertNode(G, 'G');
    InsertNode(G, 'H');

    adrNode A = FindNode(G, 'A');
    adrNode B = FindNode(G, 'B');
    adrNode C = FindNode(G, 'C');
    adrNode D = FindNode(G, 'D');
    adrNode E = FindNode(G, 'E');
    adrNode F = FindNode(G, 'F');
    adrNode Gnode = FindNode(G, 'G');
    adrNode H = FindNode(G, 'H');

    ConnectNode(A, B);
    ConnectNode(A, C);
    ConnectNode(B, D);
    ConnectNode(B, E);
    ConnectNode(C, F);
    ConnectNode(C, Gnode);
    ConnectNode(D, H);
    ConnectNode(E, H);
    ConnectNode(F, H);
    ConnectNode(Gnode, H);

    PrintInfoGraph(G);

    ResetVisited(G);
    cout << "DFS dari A: ";
    PrintDFS(G, A);
    cout << endl;

    return 0;
}
```
### Output Unguided 2 :

##### Output 2
![Output 2](https://github.com/Cupa0ng/109082500021_Gilang-Haryo-Yudianto_Pertemuan14-Graph/blob/main/OutputNomor2/OutputNomor2.png)

Ketiga file kode tersebut mengembangkan implementasi ADT graf tak berarah sebelumnya dengan menyertakan fungsi ResetVisited serta prosedur rekursif PrintDFS(Graph G, adrNode N) pada berkas graph.h dan graph.cpp. Di dalam prosedur PrintDFS, simpul awal N langsung dicetak setelah statusnya ditandai menjadi visited = 1, kemudian program menelusuri daftar firstEdge milik N dan memanggil PrintDFS secara rekursif bagi setiap simpul tetangga (E->Node) yang belum dikunjungi. Mengingat sifat graf yang tidak berarah, mekanisme penandaan visited ini menjadi krusial guna mencegah terjadinya siklus penelusuran tanpa henti pada lintasan sisi yang sama.

Sementara itu, pada berkas main.cpp, setelah konstruksi simpul A hingga H beserta seluruh relasi sisinya selesai dibangun, prosedur ResetVisited(G) dieksekusi terlebih dahulu untuk mengembalikan semua status kunjungan simpul ke nilai awal 0 sebelum memanggil PrintDFS(G, A) sebagai titik awal penelusuran mendalam. Sebagai catatan penting, karena PrintDFS memanfaatkan call stack rekursif dan melewatkan parameter Graph G secara by-value, pemanggilan ResetVisited(G) harus ditempatkan di luar dan sebelum pemanggilan rekursi pertama dimulai agar perubahan status kunjungan benar-benar diterapkan pada struktur graf utama.
Apakah kamu membutuhkan bantuan lagi un

### 3. Buatlah prosedur untuk menampilkanhasil penelusuran DFS.

### graph.h
```C++
#ifndef GRAPH_H_INCLUDED
#define GRAPH_H_INCLUDED

#include <iostream>
using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
void InsertNode(Graph &G, infoGraph X);
void ConnectNode(adrNode N1, adrNode N2);
void PrintInfoGraph(Graph G);
adrNode FindNode(Graph G, infoGraph X);
void ResetVisited(Graph &G);
void PrintDFS(Graph G, adrNode N);
void PrintBFS(Graph G, adrNode N);

#endif
```

### graph.cpp
```C++
#include "graph.h"
#include <queue>

void CreateGraph(Graph &G) {
    G.first = NULL;
}

void InsertNode(Graph &G, infoGraph X) {
    adrNode nodeBaru = new ElmNode;
    nodeBaru->info = X;
    nodeBaru->visited = 0;
    nodeBaru->firstEdge = NULL;
    nodeBaru->Next = NULL;

    if (G.first == NULL) {
        G.first = nodeBaru;
    } else {
        adrNode P = G.first;
        while (P->Next != NULL) {
            P = P->Next;
        }
        P->Next = nodeBaru;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode P = G.first;
    while (P != NULL) {
        if (P->info == X) {
            return P;
        }
        P = P->Next;
    }
    return NULL;
}

void ConnectNode(adrNode N1, adrNode N2) {
    if (N1 != NULL && N2 != NULL) {
        adrEdge edge1 = new ElmEdge;
        edge1->Node = N2;
        edge1->Next = N1->firstEdge;
        N1->firstEdge = edge1;

        adrEdge edge2 = new ElmEdge;
        edge2->Node = N1;
        edge2->Next = N2->firstEdge;
        N2->firstEdge = edge2;
    }
}

void PrintInfoGraph(Graph G) {
    adrNode P = G.first;
    while (P != NULL) {
        cout << "Node " << P->info << " terhubung ke: ";
        adrEdge E = P->firstEdge;
        while (E != NULL) {
            cout << E->Node->info << " ";
            E = E->Next;
        }
        cout << endl;
        P = P->Next;
    }
}

void ResetVisited(Graph &G) {
    adrNode P = G.first;
    while (P != NULL) {
        P->visited = 0;
        P = P->Next;
    }
}

void PrintDFS(Graph G, adrNode N) {
    if (N == NULL || N->visited == 1) {
        return;
    }

    N->visited = 1;
    cout << N->info << " ";

    adrEdge E = N->firstEdge;
    while (E != NULL) {
        if (E->Node->visited == 0) {
            PrintDFS(G, E->Node);
        }
        E = E->Next;
    }
}

void PrintBFS(Graph G, adrNode N) {
    if (N == NULL) {
        return;
    }

    queue<adrNode> Q;
    N->visited = 1;
    Q.push(N);

    while (!Q.empty()) {
        adrNode curr = Q.front();
        Q.pop();
        cout << curr->info << " ";

        adrEdge E = curr->firstEdge;
        while (E != NULL) {
            if (E->Node->visited == 0) {
                E->Node->visited = 1;
                Q.push(E->Node);
            }
            E = E->Next;
        }
    }
}
```


### main.cpp 
```C++
#include "graph.h"

int main() {
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');
    InsertNode(G, 'G');
    InsertNode(G, 'H');

    adrNode A = FindNode(G, 'A');
    adrNode B = FindNode(G, 'B');
    adrNode C = FindNode(G, 'C');
    adrNode D = FindNode(G, 'D');
    adrNode E = FindNode(G, 'E');
    adrNode F = FindNode(G, 'F');
    adrNode Gnode = FindNode(G, 'G');
    adrNode H = FindNode(G, 'H');

    ConnectNode(A, B);
    ConnectNode(A, C);
    ConnectNode(B, D);
    ConnectNode(B, E);
    ConnectNode(C, F);
    ConnectNode(C, Gnode);
    ConnectNode(D, H);
    ConnectNode(E, H);
    ConnectNode(F, H);
    ConnectNode(Gnode, H);

    PrintInfoGraph(G);

    ResetVisited(G);
    cout << "DFS dari A: ";
    PrintDFS(G, A);
    cout << endl;

    ResetVisited(G);
    cout << "BFS dari A: ";
    PrintBFS(G, A);
    cout << endl;

    return 0;
}
```
### Output Unguided 3 :

##### Output 3
![Output 3](https://github.com/Cupa0ng/109082500021_Gilang-Haryo-Yudianto_Pertemuan14-Graph/blob/main/OutputNomor3/OutputNomor3.png)

Ketiga berkas program tersebut menyempurnakan ADT graf tak berarah dengan menambahkan deklarasi void PrintBFS(Graph G, adrNode N); pada graph.h beserta realisasinya di graph.cpp yang memanfaatkan struktur data antrean queue<adrNode> dari pustaka <queue>. Di dalam prosedur PrintBFS, simpul awal N segera ditandai dengan status visited = 1 dan dimasukkan ke dalam antrean. Selanjutnya, selama antrean belum kosong, program akan mengambil elemen terdepan melalui Q.front(), menampilkan nilainya, lalu memasukkan seluruh simpul tetangga (E->Node) yang masih berstatus visited == 0 ke dalam antrean sembari langsung menandai status kunjungannya guna menghindari duplikasi simpul di dalam antrean.

Di sisi lain, pada berkas main.cpp, setelah eksekusi PrintDFS(G, A) rampung, prosedur ResetVisited(G) kembali dijalankan untuk mengatur ulang seluruh nilai visited simpul menjadi 0 sebelum memulai PrintBFS(G, A). Tahapan reset ini harus dieksekusi di luar prosedur karena parameter Graph G pada PrintBFS dilewatkan secara by-value, sehingga penelusuran melebar dari simpul A dapat menjangkau setiap tingkatan simpul secara tepat tanpa terganggu oleh sisa penandaan dari proses penelusuran sebelumnya.
Apakah ada bagian teks lain yang perlu diparafrasekan, atau kamu ingin aku bantu menyusun kesimpulan akhir dari seluruh rangkaian latihan graf ini?

## Kesimpulan
Modul 14 merangkum teori sekaligus penerapan praktis struktur data Graph berbasis multilist dinamis, yang mencakup graf berarah, graf tak berarah, topological sort, hingga algoritma penelusuran DFS dan BFS. Melalui penyimpanan simpul (ElmNode) dan senarai ketetanggaan (ElmEdge) yang saling terhubung lewat pointer firstEdge dan Next, operasi penambahan simpul, penyambungan sisi dua arah, serta penjelajahan graf dapat dieksekusi secara fleksibel tanpa terbatasi kapasitas matriks statis.

Dari sisi algoritmik, modul ini menguraikan penanganan relasi ketergantungan menggunakan topological sort pada DAG (berbasis pelacakan predecessor serta pendeteksian siklus) alongside teknik penelusuran graf lewat DFS (penjelajahan mendalam dengan rekursi atau stack) dan BFS (penjelajahan melebar per tingkat memakai queue). Keakuratan hasil eksekusinya sangat bergantung pada kedisiplinan mengelola penanda visited dan mengeksekusi prosedur reset sebelum penelusuran dimulai guna mencegah infinite loop maupun tercampurnya jejak penelusuran sebelumnya.

## Referensi
[1] Deitel, P., & Deitel, H. (2017). C++ How to Program (10th ed.). Boston: Pearson.<br>
[2] Liem, I. (2003). Diktat Pemrograman Prosedural. Bandung: Departemen Teknik Informatika Institut Teknologi Bandung.<br>
[3] Laboratorium Informatika Fakultas Informatika Telkom University. (n.d.). Modul 4: Singly Linked List (Bagian Pertama), Modul Praktikum Struktur Data.<br>
[4] cppreference.com. (n.d.). new expression dan delete expression. https://en.cppreference.com/w/cpp/language/new<br>

