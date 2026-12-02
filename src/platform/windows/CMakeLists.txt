enable_language(RC)

execute_process(COMMAND git rev-parse HEAD WORKING_DIRECTORY "${PROJECT_SOURCE_DIR}"
    OUTPUT_VARIABLE PANEBIND_V1_SHA OUTPUT_STRIP_TRAILING_WHITESPACE)
add_library(panebind_windows_product STATIC
    product/window_catalog.cpp
    product/window_writer.cpp
    product/input_service.cpp
    product/settings_window.cpp
    product/settings_edit_dialogs.cpp
    product/visual_recovery.cpp
    product/product_app.cpp
    operations/window_translation.cpp
    operations/gesture_input_shield.cpp)
target_link_libraries(panebind_windows_product PUBLIC panebind_core PRIVATE
    user32 gdi32 dwmapi advapi32 ole32 uuid shell32 comctl32 comdlg32 wtsapi32)
target_compile_definitions(panebind_windows_product PRIVATE
    NOMINMAX WIN32_LEAN_AND_MEAN UNICODE _UNICODE WINVER=0x0A00 _WIN32_WINNT=0x0A00)
set_source_files_properties(product/product_app.cpp product/input_service.cpp PROPERTIES
    COMPILE_DEFINITIONS "PANEBIND_BUILD_SHA=\"${PANEBIND_V1_SHA}\"")
panebind_enable_warnings(panebind_windows_product)

add_executable(panebind WIN32 ../../app/v1_main.cpp product/product.rc)
set_source_files_properties(product/product.rc PROPERTIES
    OBJECT_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/product/product.manifest")
target_link_libraries(panebind PRIVATE panebind_windows_product)
target_compile_definitions(panebind PRIVATE
    NOMINMAX WIN32_LEAN_AND_MEAN UNICODE _UNICODE WINVER=0x0A00 _WIN32_WINNT=0x0A00)
if(MSVC)
    target_link_options(panebind PRIVATE /MANIFEST:NO)
endif()
panebind_enable_warnings(panebind)

if(BUILD_TESTING)
    add_executable(panebind-v1-catalog-rule-tests product/window_catalog.cpp)
    target_compile_definitions(panebind-v1-catalog-rule-tests PRIVATE
        PANEBIND_V1_CATALOG_RULE_TEST UNICODE _UNICODE NOMINMAX WIN32_LEAN_AND_MEAN _WIN32_WINNT=0x0A00)
    target_link_libraries(panebind-v1-catalog-rule-tests PRIVATE panebind_windows_product)
    add_test(NAME v1-catalog-rules COMMAND panebind-v1-catalog-rule-tests)

    add_executable(panebind-v1-recovery-tests product/visual_recovery.cpp)
    target_compile_definitions(panebind-v1-recovery-tests PRIVATE
        PANEBIND_VISUAL_RECOVERY_MODEL_TEST UNICODE _UNICODE NOMINMAX WIN32_LEAN_AND_MEAN _WIN32_WINNT=0x0A00)
    target_link_libraries(panebind-v1-recovery-tests PRIVATE panebind_windows_product)
    add_test(NAME v1-recovery COMMAND panebind-v1-recovery-tests)

    add_executable(panebind-v1-writer-tests product/window_writer_tests.cpp)
    target_compile_definitions(panebind-v1-writer-tests PRIVATE UNICODE _UNICODE)
    target_link_libraries(panebind-v1-writer-tests PRIVATE panebind_windows_product)
    add_test(NAME v1-writer COMMAND panebind-v1-writer-tests)

    add_executable(panebind-v1-input-route-tests ../../../tests/core/v1_input_route_tests.cpp)
    target_compile_definitions(panebind-v1-input-route-tests PRIVATE UNICODE _UNICODE)
    target_link_libraries(panebind-v1-input-route-tests PRIVATE panebind_windows_product)
    add_test(NAME v1-input-route COMMAND panebind-v1-input-route-tests)
    foreach(target IN ITEMS panebind-v1-catalog-rule-tests panebind-v1-recovery-tests
                            panebind-v1-writer-tests panebind-v1-input-route-tests)
        panebind_enable_warnings(${target})
    endforeach()
    set_tests_properties(v1-catalog-rules v1-recovery v1-writer v1-input-route PROPERTIES LABELS offline)
endif()
