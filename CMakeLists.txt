cmake_minimum_required(VERSION 3.22)
if(NOT COMMAND idf_component_register)
    message(FATAL_ERROR "This driver is an ESP-IDF component. Run tools/test_library.py for host contract tests.")
endif()
idf_component_register(SRCS "TwaiController.cpp"
    INCLUDE_DIRS "." "include" REQUIRES esp_driver_twai esp_driver_gpio freertos
    PRIV_REQUIRES esp_timer freertos)
target_compile_features(${COMPONENT_LIB} PUBLIC cxx_std_20)
