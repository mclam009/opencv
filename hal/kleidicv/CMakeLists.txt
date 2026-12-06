project(kleidicv_hal)

if(HAVE_KLEIDICV)
  option(KLEIDICV_ENABLE_SME2 "" OFF) # not compatible with some CLang versions in NDK
  option(KLEIDICV_USE_CV_NAMESPACE_IN_OPENCV_HAL "" OFF)
  include("${KLEIDICV_SOURCE_PATH}/adapters/opencv/CMakeLists.txt")
  # HACK to suppress adapters/opencv/kleidicv_hal.cpp:343:12: warning: unused function 'from_opencv' [-Wunused-function]
  target_compile_options( kleidicv_hal PRIVATE
      $<TARGET_PROPERTY:kleidicv,COMPILE_OPTIONS>
      "-Wno-old-style-cast" "-Wno-unused-function"
  )
  # KleidiCV 26.09's add_abs_with_threshold_neon.cpp (std::abs) and median_blur_large_hist_neon.cpp (malloc, free) do
  # not include <cstdlib>, which libc++ 23 no longer brings in through other headers.
  if(CMAKE_CXX_COMPILER_ID MATCHES "Clang|GNU" AND NOT CV_CLANG_CL)
    foreach(_kleidicv_tgt kleidicv kleidicv_neon kleidicv_thread kleidicv_sve2 kleidicv_sme kleidicv_sme2)
      if(TARGET ${_kleidicv_tgt})
        target_compile_options(${_kleidicv_tgt} PRIVATE "$<$<COMPILE_LANGUAGE:CXX>:SHELL:-include cstdlib>")
      endif()
    endforeach()
  endif()
  if(CV_CLANG_CL)
    foreach(_kleidicv_tgt kleidicv kleidicv_neon kleidicv_thread kleidicv_sve2 kleidicv_sme kleidicv_sme2 kleidicv_hal)
      if(TARGET ${_kleidicv_tgt})
        target_compile_options(${_kleidicv_tgt} PRIVATE "-Wno-everything")
      endif()
    endforeach()
  endif()
endif()
