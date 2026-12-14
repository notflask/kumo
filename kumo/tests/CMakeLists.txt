add_executable(kumo_tests 
    httprequest_test.cpp 
    httpresponse_test.cpp 
    socket_test.cpp
    multithreading_test.cpp
)

target_link_libraries(kumo_tests PRIVATE kumo GTest::gtest_main)

include(GoogleTest)
gtest_discover_tests(kumo_tests)
