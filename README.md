# Exemplo Minimalista de GDExtension em C++ para Godot

> Projeto minimalista e didático demonstrando como criar, compilar e usar extensões **GDExtension em C++** (`godot-cpp`) na **Godot Engine 4.8**, acompanhado de exemplos comparativos em C++ e GDScript.

**Versão do Godot:** Godot 4.8 (compatibilidade mínima 4.6)

![Demonstração do nó GDExample em C++](docs/media/demo.gif)

## Sobre o Projeto

Este repositório reúne um ponto de partida enxuto para desenvolvimento com **GDExtension** em C++ na Godot 4, além de pequenos exemplos focados em tópicos práticos do dia a dia: registro de propriedades no Inspetor, sinais, coleções (`Array`, `Dictionary`, `TypedArray`, STL), passagem de parâmetros, `Ref<Resource>`, `Object::cast_to`, cópia sob demanda (Copy-on-Write) e threads em GDScript.

## Exemplos Incluídos

### Código C++ ([`src/`](src/))

| Arquivo | O que demonstra |
| --- | --- |
| [`GDExample.h`](src/GDExample.h) / [`.cpp`](src/GDExample.cpp) | Classe principal registrada em [`register_types.cpp`](src/register_types.cpp): estende `Sprite2D`, anima posição em `_process`, expõe propriedade `variavel_do_export`, sinal `position_changed`, array tipado `scenes` e método `minha_funcao()` |
| [`ExportExample.h`](src/ExportExample.h) / [`.cpp`](src/ExportExample.cpp) | Exportação de `int`, `float`, `bool`, `Vector2`, `NodePath`, `PackedScene` e `Array` de `PackedScene` no Inspetor |
| [`SignalExample.h`](src/SignalExample.h) / [`.cpp`](src/SignalExample.cpp) | Declaração (`ADD_SIGNAL`), emissão (`emit_signal`) e conexão de sinais com `Callable` |
| [`CollectionExample.h`](src/CollectionExample.h) / [`.cpp`](src/CollectionExample.cpp) | Uso comparativo de `Array`, `Dictionary`, `TypedArray<int>`, `std::vector`, `std::map` e arrays C |
| [`CopyOnWriteExample.h`](src/CopyOnWriteExample.h) / [`.cpp`](src/CopyOnWriteExample.cpp) | Comportamento de Copy-on-Write em containers da Godot |
| [`VectorParamExample.h`](src/VectorParamExample.h) / [`.cpp`](src/VectorParamExample.cpp) | Diferença entre passagem de `std::vector` por valor e por referência em C++ |
| [`GetNodeCastExample.h`](src/GetNodeCastExample.h) / [`.cpp`](src/GetNodeCastExample.cpp) | Busca de nós com `get_node` e cast seguro via `Object::cast_to<T>` |
| [`NodeSetupExample.h`](src/NodeSetupExample.h) / [`.cpp`](src/NodeSetupExample.cpp) | Configuração de nós e ciclo de vida (`_ready`) |
| [`ResourceRefExample.h`](src/ResourceRefExample.h) / [`.cpp`](src/ResourceRefExample.cpp) | Carregamento de recursos com `ResourceLoader::get_singleton()->load()` e gerenciamento com `Ref<T>` |

### Scripts GDScript Comparativos ([`projeto-com-cmaismais/script/`](projeto-com-cmaismais/script/))

- [`node.gd`](projeto-com-cmaismais/script/node.gd) — Script da cena principal [`node.tscn`](projeto-com-cmaismais/node.tscn)
- [`ExportExample.gd`](projeto-com-cmaismais/script/ExportExample.gd) — Equivalente em GDScript de exportações no Inspetor
- [`SignalExample.gd`](projeto-com-cmaismais/script/SignalExample.gd) — Equivalente em GDScript de sinais
- [`CollectionExample.gd`](projeto-com-cmaismais/script/CollectionExample.gd) — Equivalente em GDScript de coleções
- [`CrivoDeEratostenes.gd`](projeto-com-cmaismais/script/CrivoDeEratostenes.gd) — Benchmark simples (Crivo de Eratóstenes)
- [`ThreadTaskExample.gd`](projeto-com-cmaismais/script/ThreadTaskExample.gd) — Uso de threads em GDScript
- [`TypingComparisonExample.gd`](projeto-com-cmaismais/script/TypingComparisonExample.gd) — Comparativo de tipagem estática vs dinâmica

## Requisitos

- **Godot Engine:** 4.8 (compatível com 4.6+)
- **Compilador C++17:** GCC, Clang (Linux/macOS) ou MSVC (Windows)
- **Build:** **CMake** (3.17+) **ou** **SCons** + Python 3.6+

## Como Compilar e Executar

### 1. Clone o repositório com submódulos

```bash
git clone --recursive https://github.com/GuaraProductions/Godot-GDExtension-minimalist-example.git
cd Godot-GDExtension-minimalist-example
```

Se já clonou sem `--recursive`:

```bash
git submodule update --init --recursive
```

### 2. Compile a extensão C++

**Opção A — CMake ([`CMakeLists.txt`](CMakeLists.txt)):**

```bash
# Build Debug
cmake -B build -DCMAKE_BUILD_TYPE=Debug -DGODOTCPP_TARGET=template_debug
cmake --build build -j

# Build Release
cmake -B build-release -DCMAKE_BUILD_TYPE=Release -DGODOTCPP_TARGET=template_release
cmake --build build-release -j
```

**Opção B — SCons ([`SConstruct`](SConstruct)):**

```bash
# Build Debug
scons target=template_debug

# Build Release
scons target=template_release
```

A biblioteca compilada é gravada automaticamente em `projeto-com-cmaismais/addons/meu-plugin-em-cpp/bin/`, referenciada pelo manifesto [`meu-plugin.gdextension`](projeto-com-cmaismais/addons/meu-plugin-em-cpp/meu-plugin.gdextension).

### 3. Abra na Godot 4.8

1. Abra a **Godot 4.8**, clique em **Importar** e selecione [`projeto-com-cmaismais/project.godot`](projeto-com-cmaismais/project.godot).
2. A extensão é carregada automaticamente; adicione um nó **`GDExample`** em qualquer cena ou instancie via GDScript:

```gdscript
var example = GDExample.new()
example.variavel_do_export = 42
example.minha_funcao() # Imprime o valor via C++
```

> **Dica:** Para testar as demais classes de exemplo (`ExportExample`, `SignalExample`, `CollectionExample`, etc.) diretamente no Editor, basta registrá-las em [`src/register_types.cpp`](src/register_types.cpp) com `ClassDB::register_class<SuaClasse>()` e recompilar.

## Estrutura do Projeto

- [`src/`](src/) — Código-fonte C++ da extensão e [`register_types.cpp`](src/register_types.cpp)
- [`projeto-com-cmaismais/`](projeto-com-cmaismais/) — Projeto Godot 4.8 de demonstração:
  - [`project.godot`](projeto-com-cmaismais/project.godot) — Configuração do projeto
  - [`node.tscn`](projeto-com-cmaismais/node.tscn) — Cena principal
  - [`addons/meu-plugin-em-cpp/meu-plugin.gdextension`](projeto-com-cmaismais/addons/meu-plugin-em-cpp/meu-plugin.gdextension) — Manifesto da GDExtension
  - [`script/`](projeto-com-cmaismais/script/) — Scripts GDScript de exemplo
- [`CMakeLists.txt`](CMakeLists.txt) e [`SConstruct`](SConstruct) — Configuração de build
- [`LICENSE`](LICENSE) — Licença MIT

## Licença

Este projeto está licenciado sob a licença MIT — veja [`LICENSE`](LICENSE) para mais detalhes.
