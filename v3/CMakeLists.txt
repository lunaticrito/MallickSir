cmake_minimum_required(VERSION 3.16)
project(MathEngine VERSION 1.0)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

include_directories(include)

set(DSA_SOURCES
    src/array_ops.cpp
    src/stack_queue.cpp
    src/expression_engine.cpp
    src/singly_linked.cpp
    src/doubly_linked.cpp
    src/sorting.cpp
    src/bst.cpp
    src/bit.cpp
    src/heap.cpp
    src/graph.cpp
    src/math_engine.cpp
)

# ── Terminal build (Phase 1) ──────────────────────────────────────────────────
add_executable(MathEngine
    ${DSA_SOURCES}
    ui/terminal_ui.cpp
)

# ── Qt build (Phase 2) — uncomment when ready ─────────────────────────────────
# find_package(Qt6 REQUIRED COMPONENTS Widgets)
# add_executable(MathEngineQt
#     ${DSA_SOURCES}
#     ui/qt_ui.cpp          # only this file changes
# )
# target_link_libraries(MathEngineQt Qt6::Widgets)
