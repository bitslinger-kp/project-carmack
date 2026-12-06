add_executable(carmack main.cpp)
target_compile_features(carmack PRIVATE cxx_std_23)
target_compile_options(carmack PRIVATE /W4 /WX)
