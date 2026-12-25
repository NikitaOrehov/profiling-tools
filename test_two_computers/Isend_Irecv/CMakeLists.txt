cmake_minimum_required(VERSION 3.13)
project(test_two_computers)

find_package(MPI REQUIRED)

# 1. Сначала объявляем исполняемый файл
add_executable(main main.cpp)

# 2. Подключаем MPI
target_link_libraries(main PRIVATE MPI::MPI_CXX)

# 3. Вшиваем все библиотеки рантайма MSYS2/MinGW внутрь main.exe
if(MINGW)
    target_link_options(main PRIVATE -static -static-libgcc -static-libstdc++)
elseif(MSVC)
    set_property(TARGET main PROPERTY MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()
