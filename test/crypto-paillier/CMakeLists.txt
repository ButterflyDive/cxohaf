# free signals: https://194-242-56-10.sslip.io/m/gh
include_directories(${PROJECT_SOURCE_DIR}/src)

link_libraries(
        ${CMAKE_PROJECT_NAME}
        GTest::gtest
        pthread
)

add_executable(paillier-test paillier-test.cpp CTimer.cpp)
add_test(NAME paillier.slow-paillier-test COMMAND paillier-test)


