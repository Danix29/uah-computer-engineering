<img src="https://capsule-render.vercel.app/api?type=waving&color=00599C&height=160&section=header&text=estructuras-datos&fontSize=30&fontColor=FFFFFF&fontAlignY=40&desc=Estructuras%20de%20Datos%20%7C%20UAH%202025-26&descAlignY=60&descColor=9FE1CB" width="100%"/>

<div align="center">

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Memory](https://img.shields.io/badge/Dynamic%20Memory-4EAA25?style=for-the-badge)
![UAH](https://img.shields.io/badge/UAH-GII-085041?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-1D9E75?style=for-the-badge)

</div>

---

## About

**Asignatura:** Estructuras de Datos · UAH GII · Curso 2025-26

Design and implementation of fundamental data structures in C using dynamic memory allocation. Analysis of time and space complexity for each structure.

---

## Topics covered

| Structure | Operations | Complexity |
|-----------|-----------|------------|
| Linked lists (simple, double, circular) | Insert, delete, search, reverse | O(n) search, O(1) insert at head |
| Stacks (LIFO) | push, pop, peek, isEmpty | O(1) all operations |
| Queues (FIFO) | enqueue, dequeue, front | O(1) all operations |
| Binary trees | insert, search, traversals (pre/in/post) | O(log n) avg, O(n) worst |
| Binary search trees | insert, delete, search | O(log n) avg |
| Hash tables | insert, search, delete, collision handling | O(1) avg |

---

## Practices

| # | Name | Description |
|---|------|-------------|
| P1 | Editorial order system | **editorial-orders** — FIFO queue + LIFO stack with dynamic linked nodes. Order management system for a publishing house |

---

## Memory management patterns

```c
// Node allocation
typedef struct Node {
    int data;
    struct Node* next;
} Node;

Node* createNode(int value) {
    Node* node = (Node*)malloc(sizeof(Node));
    if (!node) { perror("malloc failed"); exit(1); }
    node->data = value;
    node->next = NULL;
    return node;
}

// Always free after use
void destroyList(Node* head) {
    Node* current = head;
    while (current) {
        Node* next = current->next;
        free(current);
        current = next;
    }
}
```

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=00599C&height=100&section=footer" width="100%"/>

*Estructuras de Datos · UAH GII · 2025-26*
</div>
