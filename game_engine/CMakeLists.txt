# CMakeList.txt: proyecto de CMake para GameEngine, incluya el origen y defina
# la lógica específica del proyecto aquí.
#

# Agregue un origen al ejecutable de este proyecto.
add_executable (GameEngine "main.cpp")

target_compile_features (GameEngine PRIVATE cxx_std_20)
target_link_libraries (GameEngine PRIVATE SDL3::SDL3)

if (CMAKE_VERSION VERSION_GREATER 3.12)
  set_property(TARGET GameEngine PROPERTY CXX_STANDARD 20)
endif()

# TODO: Agregue pruebas y destinos de instalación si es necesario.
