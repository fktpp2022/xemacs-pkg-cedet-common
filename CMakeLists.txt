# cedet-common - Common files for CEDET development environment.
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-cedet-common VERSION 1.04 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_cedet-common "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

file(GLOB _data_1_files "${CMAKE_CURRENT_SOURCE_DIR}/icons/*.xpm")

xemacs_add_package(
  NAME cedet-common
  VERSION 1.04
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES xemacs-base edebug
  MAINTAINER "XEmacs Development Team <xemacs-beta@xemacs.org>"
  AUTHOR_VERSION 1.0pre4

  ELCS
    cedet.elc cedet-compat.elc cedet-autogen.elc
    cedet-edebug.elc cedet-files.elc cedet-load.elc
    ezimage.elc fame.elc
    inversion.elc mode-local.elc
    pprint.elc sformat.elc working.elc

  EXTRA_SOURCES ChangeLog.upstream

  DATA_1_FILES ${_data_1_files}
  DATA_1_DEST "ezimage"
)
