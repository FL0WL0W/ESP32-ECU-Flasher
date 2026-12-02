idf_component_register(SRCS "main.cpp" "http_server.cpp" "mount.c"
                    INCLUDE_DIRS "."
                    EMBED_FILES "Kernel-E38.bin" "Kernel-E92.bin"
                    PRIV_REQUIRES esp_EmbeddedIOServices esp_driver_gpio esp_driver_gptimer esp_adc esp_driver_ledc esp_driver_uart esp_driver_spi esp_driver_uart esp_ringbuf esp_http_server fatfs esp_wifi nvs_flash driver app_update spiffs MMROFS spi_flash)


include(FetchContent)
FetchContent_Declare(ECUService
    GIT_REPOSITORY https://github.com/FL0WL0W/ECUService.git
    GIT_TAG main
    GIT_SHALLOW TRUE
    SOURCE_DIR ${CMAKE_SOURCE_DIR}/libs/ECUService)
# Use the local extraction until it is published. Fetch from GitHub otherwise.
if(NOT DEFINED FETCHCONTENT_SOURCE_DIR_ECUSERVICE AND EXISTS "${CMAKE_SOURCE_DIR}/../ECUService/CMakeLists.txt")
    set(FETCHCONTENT_SOURCE_DIR_ECUSERVICE "${CMAKE_SOURCE_DIR}/../ECUService")
endif()
FetchContent_MakeAvailable(ECUService)
target_link_libraries(${COMPONENT_LIB} PRIVATE ECUService)
