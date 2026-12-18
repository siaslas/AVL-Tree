# AVL Tree

A C++ command-line student-record manager backed by an AVL tree. It supports insertion, removal, lookup by name or ID, traversals, level count, and removal by inorder position.

## Setup

Requires a C++14 compiler, CMake 3.27+, Git, and network access during the first configure to fetch Catch2 v2.13.7.

```bash
git clone https://github.com/siaslas/AVL-Tree.git
cd AVL-Tree
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

## Usage

Run `./build/AVL_Tree` and enter the number of commands followed by one command per line:

```text
3
insert "Alice Example" 12345678
search 12345678
printInorder
```

Other commands include `remove <id>`, `search "Name"`, `printPreorder`, `printPostorder`, `printLevelCount`, and `removeInorder <index>`. Use complete, well-formed commands; malformed input is not handled consistently. With multi-configuration generators, the binary may be under `build/Debug/` and CTest needs `-C Debug`.

Implementation is in `src/`; Catch2 cases are in `tests/test_avl.cpp`.
