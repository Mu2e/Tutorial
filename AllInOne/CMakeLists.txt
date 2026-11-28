cet_build_plugin(All01 art::module
    REG_SOURCE src/All01_module.cc
    LIBRARIES REG
      art_root_io::TFileService_service

      Offline::RecoDataProducts
      ROOT::Hist
      ROOT::Tree
)

cet_build_plugin(NominalTrackerGeom art::module
    REG_SOURCE src/NominalTrackerGeom_module.cc
    LIBRARIES REG
      Offline::DataProducts
      Offline::GeometryService
      Offline::TrackerGeom
)

cet_build_plugin(StrawDigiStudy art::module
    REG_SOURCE src/StrawDigiStudy_module.cc
    LIBRARIES REG
      art_root_io::TFileService_service

      Offline::RecoDataProducts
      ROOT::Hist
)

# all01_grid.fcl does #include "Tutorial/AllInOne/fcl/all01.fcl", so the
# installed layout must reproduce that path below the fhicl directory.
install_fhicl(SUBDIRS fcl SUBDIRNAME Tutorial/AllInOne/fcl)

install_source(SUBDIRS src)
