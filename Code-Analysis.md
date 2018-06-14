## Relation btw SubWindow and RenderTexture

* AirSimGameMode
  * SimHUD
* SimHUDWidget
  * C++ Functions + BluePrint Functions (http://api.unrealengine.com/INT/Programming/Introduction/index.html)
* SimHUD
  * Create SimHUDWidget in ASimHUD::ASimHUD()
  * PAWN
    * 3 x PIPCamera

### Important code for module relation understanding
```
// Relation btw Pawn and ASimHUD

void ASimHUD::initializeSubWindows()
{
    auto wrapper = simmode_->getFpvVehiclePawnWrapper();
    auto camera_count = wrapper->getCameraCount();

    //setup defaults
    if (camera_count > 0) {
        subwindow_cameras_[0] = wrapper->getCamera(0);
        subwindow_cameras_[1] = wrapper->getCamera(0); //camera_count > 3 ? 3 : 0
        subwindow_cameras_[2] = wrapper->getCamera(0); //camera_count > 4 ? 4 : 0
    }
    else
        subwindow_cameras_[0] = subwindow_cameras_[1] = subwindow_cameras_[2] = nullptr;


    for (size_t window_index = 0; window_index < AirSimSettings::kSubwindowCount; ++window_index) {

        const auto& subwindow_setting = AirSimSettings::singleton().subwindow_settings.at(window_index);

        if (subwindow_setting.camera_id >= 0 && subwindow_setting.camera_id < camera_count)
            subwindow_cameras_[subwindow_setting.window_index] = wrapper->getCamera(subwindow_setting.camera_id);
        else
            UAirBlueprintLib::LogMessageString("CameraID in <SubWindows> element in settings.json is invalid",
                std::to_string(window_index), LogDebugLevel::Failure);
    }

}

...
// SimHUDWidget <-> PIPCamera's RenderTarget
void ASimHUD::updateWidgetSubwindowVisibility()
{
    for (int window_index = 0; window_index < AirSimSettings::kSubwindowCount; ++window_index) {
        APIPCamera* camera = subwindow_cameras_[window_index];
        ImageType camera_type = getSubWindowSettings().at(window_index).image_type;

        bool is_visible = getSubWindowSettings().at(window_index).visible && camera != nullptr;

        if (camera != nullptr)
            camera->setCameraTypeEnabled(camera_type, is_visible);

        widget_->setSubwindowVisibility(window_index,
            is_visible,
            is_visible ? camera->getRenderTarget(camera_type, false) : nullptr
        );
    }
}

...

// Key Input Setup
void ASimHUD::setupInputBindings()
{
    UAirBlueprintLib::EnableInput(this);

    UAirBlueprintLib::BindActionToKey("inputEventToggleRecording", EKeys::R, this, &ASimHUD::inputEventToggleRecording);
    UAirBlueprintLib::BindActionToKey("InputEventToggleReport", EKeys::Semicolon, this, &ASimHUD::inputEventToggleReport);
    UAirBlueprintLib::BindActionToKey("InputEventToggleHelp", EKeys::F1, this, &ASimHUD::inputEventToggleHelp);
    UAirBlueprintLib::BindActionToKey("InputEventToggleTrace", EKeys::T, this, &ASimHUD::inputEventToggleTrace);

    UAirBlueprintLib::BindActionToKey("InputEventToggleSubwindow0", EKeys::One, this, &ASimHUD::inputEventToggleSubwindow0);
    UAirBlueprintLib::BindActionToKey("InputEventToggleSubwindow1", EKeys::Two, this, &ASimHUD::inputEventToggleSubwindow1);
    UAirBlueprintLib::BindActionToKey("InputEventToggleSubwindow2", EKeys::Three, this, &ASimHUD::inputEventToggleSubwindow2);
    UAirBlueprintLib::BindActionToKey("InputEventToggleAll", EKeys::Zero, this, &ASimHUD::inputEventToggleAll);
}
```
## ImageType (Plugins\AirSim\Source\AirLib\include\common\ImageCaptureBase.hpp)
```
    enum class ImageType : uint { //this indexes to array
        Scene = 0, 
        DepthPlanner, 
        DepthPerspective,
        DepthVis, 
        DisparityNormalized,
        Segmentation,
        SurfaceNormals,
        Infrared,
        Count //must be last
    };
```