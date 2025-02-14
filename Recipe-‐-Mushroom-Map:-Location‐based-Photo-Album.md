# Introduction

This recipe describes how to create a Location-based Photo Album in the form of a Mushroom Map, using the game engine Unity.

The app takes the user’s gps location and displays it on a 3D map in 2 versions: Walkable and Topdown. The user is able to make photos (of mushrooms or nature) using a Camera functionality, give the photo a title and choose a sticker. Stickers will then be displayed on the map, showing the player where they have found a mushroom (or similar nature things). All taken photos are display in a photo album, together with its title, sticker, and the location where it was found (with latitude and longitude coordinates). The user can also click stickers on the map to display the photo in the photo album. Additionally, the app integrated a leveling system, with the user getting experience points and leveling up by walking distance and/or taking photos.

_(by Verena Kremsmayr, s2310629015, and Lara Greinecker, s2310629007)_

---

# Table of Contents

* Ingredients
* Setup
* Instructions
    * Setting up the Maps
    * The Player and their GPS Location
    * Connecting the Maps
    * Making Photos
    * Saving Photos and other Data
    * Displaying all taken Photos
    * Choosing Stickers for Photos
    * Displaying Stickers on the Map
    * Displaying the Player Icon on the Map
    * Leveling Up
    * Build and Play
* Showcase
* Utils

---

# Ingredients

Hardware:
* A working Android Phone (minimum requirements: Android 10.0, API Level 29)
* A PC able to run Unity

Software:
* Unity (version 2022.3.29f1)
* Unity module: Android Build Support
* Unity Packages:
    * 2D Sprite
    * Niantic Maps SDK ([Github Repo](https://github.com/niantic-lightship/maps-upm.git));
      Install Samples:
        * Top-Down Camera Sample
        * Third-Person Camera Sample
        Map Theming Sample (if you want to change the look of your map)

Assets:
* 2D Assets for UI and visuals
* a 3D model of a character with animations (idle, walk, idle-interrupt)
* Utils (scripts at the end of this recipe)

---

# Setup

To be able to start working on this project, all necessary Ingredients need to be installed and readily usable.
* The Android Build Support can be installed through the Unity Hub by going to _Installs > Unity (2022.3.29f1) > Settings > Add modules_
* The Unity Packages can be installed inside the Unity Editor through the Package Manager _(Windows > Package Manager > Unity Registry)_

First, the Build Platform has to be changed to Android, which can be done through the Build Settings _(File > Build Settings)_. Next, all necessary setups for the environment have to be done. By going to the Player Settings _(Edit > Project Settings > Player > Android Settings)_, inside Other Settings, change the _Minimum API Level_ to “Android 10.0 (API level 29)”, or to the needed API level of your phone, and the _Target API Level_ to “Automatic (highest installed)”. _Active Input Handling*_ should be set to “Input Manager (Old)”.

Following that, the game’s aspect ratio should be set to the mobile aspect ratio. This can be done by going to the Game window and changing the aspect ratio to “1920x1080 Portrait” or any other Portrait resolution.

And as the last point, create three scenes in the Project window, which should be called “M_Main”, “M_Topdown” and “M_Walkable”, which will be the three scenes that hold the whole app.

---

# Instructions

The development of the app will be made in an order that allows the developer to test out single features. Therefore, it will start with setting up the maps, followed by setting up the camera, then the sticker functionality and lastly the leveling system.

## Setting up the Maps

First, we work in the scenes of “M_Topdown” and “M_Walkable” to set up the two different types of maps that are viewable in this app.

**“M_Topdown”** will be the scene in which we will see the GPS map from a top-view. This will also be the map in which the player can scroll around freely, finding all of the places they have already taken photos at and clicking on the stickers to see the photo taken at that time.
To set this up, we need to add _Prefabs_ that come with the Samples that we installed in the beginning. The Hierarchy of this scene should look like the following (prefabs in _italic_):
* Directional Light
* _LightshipMap_
* _OrthographicCamera_

On the _LightshipMap_, you can change the theme of your map, _Map Theme_. For this app, we used the theme “Natural_Lit_Theme_URP”. On this game object, you can also change the label language, if you wish to do so.

**“M_Walkable”** will be the scene in which we can see the map in 3D view and in which we can see the mouse, our player character, walking around.
To set this up, we also need to add Prefabs that come with the Samples that we installed in the beginning. The Hierarchy of this scene should look like the following (prefabs in _italic_):
* Directional Light
* _OrbitCamera_
    * _Camera_
* _LightshipMap_
* Player (with the _PlayerLocationController_ script)
    * PlayerModel (with the _PlayerModel_ script)

Once again, you can change the theme of your map on the _LightshipMap_. On the _OrbitCamera_ prefab, you need to assign your Player, and vice versa connect the Camera to your Player script, as well as reference the PlayerModel.
The maps should work by themselves now. However, it does not get the player’s location yet.

## The Player and their GPS Location
To be able to follow the player in the walkable map scene, we need to set up some scripts that allow accessing the phone’s GPS location and manipulating the player character.

First, we need the script that handles the GPS location. This is also a script that has been imported by installing the samples and is called _“PlayerLocationController.cs”_. We need to copy this script to our own asset folder, since certain sections inside of it need to be changed. However, for now, the only thing that needs to be changed is the namespace, changing it to _“MushroomMap.Player”_.

Next, we need the script that handles the player character model itself. For that, create a new script called _“PlayerModel.cs”_ and wrap it inside the namespace _“MushroomMap.Player”_ - this is important, so that the _PlayerLocationController_ script recognizes this script. In this script, we get the _movementDistance_ walked from _PlayerLocationController_, so it is important that we have the _UpdatePlayerState_ method in here. For our player character’s animations, we differentiate between _Idle_ (doing nothing), _Idle Interrupt_ (happens appr. all 5 seconds while being idle), _Walking_ and _Sprinting_ (the walking animation played at two times speed).

```
using UnityEngine;

namespace MushroomMap.Player
{
    public class PlayerModel : MonoBehaviour
    {
        private enum PlayerModelState
        {
            Idle,
            Walk,
            Sprint
        }

        [SerializeField] Animator _animator;
        [SerializeField] float _sprintThreshold;

        PlayerModelState _currentPlayerState = PlayerModelState.Idle;
     
        bool _waitingForIdleInterrupt;
        float _timeUntilIdleInterrupt;
        float _timePassed;


        void Update()
        {
            if (_waitingForIdleInterrupt)
            {
                _timePassed += Time.deltaTime;
                if (_timePassed >= _timeUntilIdleInterrupt)
                {
                    _animator.SetTrigger("interrupt");
                    _waitingForIdleInterrupt = false;
                    Invoke(nameof(NewIdleInterrupt), 3);
                }
            }
        }

        public void UpdatePlayerState(float movementDistance)
        {
            _animator.SetFloat("speed", movementDistance);

            if (movementDistance <= 0.5f)
            {
                _currentPlayerState = PlayerModelState.Idle;
                NewIdleInterrupt();
            }
            else if (movementDistance <= _sprintThreshold)
            {
                _waitingForIdleInterrupt = false;
                _currentPlayerState = PlayerModelState.Walk;
            }
            else
            {
                _waitingForIdleInterrupt = false;
                _currentPlayerState = PlayerModelState.Sprint;
            }
        }

        void NewIdleInterrupt()
        {
            if (!_waitingForIdleInterrupt)
            {
                _timeUntilIdleInterrupt = Random.Range(15, 30);
                _timePassed = 0;
                _waitingForIdleInterrupt = true;
            }
        }

    }
}
```

After that, the only thing missing is setting up the Player Animator. For this, we first need to add our Player Model to the Walkable scene, and then add the _Animator_ component to the player model and assign it to the script, creating the following parameters in the Animator:
* interrupt (Trigger)
* speed (Float)
The Animator is set up as followed, using a Blend Tree for the walking animation:

![image](https://github.com/user-attachments/assets/96af8d6c-7a48-49d2-b2b4-34e7e5b621bf)
![image](https://github.com/user-attachments/assets/b63ae77b-a35d-4185-ab56-829bb34e2141)

After these steps, the player character should be visible in the Walkable scene and animating correctly.

## Connecting the Maps

To connect both maps and to be able to swap between them, we need our third scene M_Main. This is where we handle all of the UI and general logic of the app. First, let’s connect our maps:
Create a script called _“SceneLoader”_ and put it into the scene:

```
using System.Collections;
using RuiUtils.Attributes;
using UnityEngine;
using UnityEngine.SceneManagement;

namespace MushroomMap.Utils
{
    public class SceneLoader : MonoBehaviour
    {
        public static SceneLoader Instance { get; private set; }

        [SerializeField, Scene] string _topDownScene;
        [SerializeField, Scene] string _walkableScene;
        [SerializeField] Animator _buttonAnim;

        string _activeScene;

        void Awake()
        {
            if (Instance != null && Instance != this)
            {
                Destroy(this);
                return;
            }

            Instance = this;
        }
        
        void Start()
        {
            _activeScene = "";
            LoadSceneAdditively(_walkableScene);
        }


        public void SwitchScene()
        {
            _buttonAnim.SetTrigger("Switch");
            if (_activeScene == _topDownScene)
                LoadSceneAdditively(_walkableScene);
            else
                LoadSceneAdditively(_topDownScene);
        }

        void LoadSceneAdditively(string sceneName)
        {
            if (SceneNameValid(sceneName))
            {
                UnloadActiveScene();
                StartCoroutine(LoadSceneAsync(sceneName, LoadSceneMode.Additive));
            }
        }

        IEnumerator LoadSceneAsync(string sceneName, LoadSceneMode mode)
        {
            AsyncOperation asyncSceneLoader = SceneManager.LoadSceneAsync(sceneName, mode);
            asyncSceneLoader.allowSceneActivation = true;

            _activeScene = sceneName;

            while (!asyncSceneLoader.isDone)
            {
                // Debug.Log("[SCENE LOADING] Loading Scene " + sceneName + ": " + asyncSceneLoader.progress);
                yield return null;
            }
        }

        void UnloadScene(string sceneName)
        {
            if (SceneNameValid(sceneName))
                StartCoroutine(UnloadSceneAsync(sceneName));
        }

        void UnloadActiveScene()
        {
            if (_activeScene != "")
                StartCoroutine(UnloadSceneAsync(_activeScene));
        }

        IEnumerator UnloadSceneAsync(string sceneName)
        {
            AsyncOperation asyncSceneLoader = SceneManager.UnloadSceneAsync(sceneName);

            _activeScene = "";

            while (!asyncSceneLoader.isDone)
            {
                // Debug.Log("[SCENE UNLOADING] Unloading Scene " + sceneName + ": " + asyncSceneLoader.progress);
                yield return null;
            }
        }

        bool SceneNameValid(string sceneName)
        {
            if (sceneName == "")
            {
                Debug.LogError("Scene Name can't be empty");
                return false;
            }

            return true;
        }
    }
}
```

Next, create a Canvas, set it to scale with the screen size (1080x1920) **(all newly added Canvas should have these settings)** and create a child game object called “UI”. Create the following hierarchy:

* SceneButtons (Animator component; Button component with an Image component, set to completely transparent, covering both buttons; the Button On Click should call _SceneLoader.SwitchScene()_)
    * TopdownButton (Image component)
    * WalkableButton (Image component)

For the Animation, you can get creative. There should be an animation for switching to the walkable scene, and one for switching to the top-down scene, with the animator using the parameter _“Switch”_ (Trigger). The Animator looks like the following:

![image](https://github.com/user-attachments/assets/e84c7704-7f2a-4c9b-8b01-ca95148cfb66)

You can see how our animation looks like in the Showcase Video below.

## Making Photos

Next, since we can already see the maps and walk around, let’s set up the Camera functionality. Create a Layer called _“CameraUI”_.

Now we add everything necessary to the M_Main scene. The scene should now have the following hierarchy:

* SceneLoader
* UI Cam (normal camera, _Culling Mask_ set to only _“CameraUI”_; active status set to _false_)
* CameraCanvas (Canvas; _Screen Space - Camera_, with the render camera being the _UI Cam_)
    * Camera (with the _PhoneCamera_ script; this object and its children should have the Layer _CameraUI_ assigned)
        * BG (black background stretching the whole screen)
        * Camera Texture (_Raw Image_ stretching the whole screen, _Aspect Ratio Fitter_ component with the mode set to “Envelope Parent”)
* Canvas
    * UI
        * SceneButtons
        * BackpackButton
            * OpenCameraButton (Button, _On Click_ calling _PhoneCamera.TurnOnCam_)
            * OpenPhotoAlbumButton (Button)
            * BackpackButton (Button, should set the _OpenCameraButton_ and _OpenPhotoAlbumButton_ active somehow, which is up to you. This is also not necessary if you just want to keep those two buttons active all of the time and remove the backpack button)
    * CameraUI (set active false)
        * PhotoButton (Button)
        * BackButton (Button)

First, we need to create the PhoneCamera script. This will be the script that handles all of the important functionality of the camera, like looking for the device’s camera, turning it on and off, and taking the photo in itself. We will also already add the methods to handle the saving of the images to this script (leave the commented out lines like this for now).

```
using System.Collections;
using UnityEditor;
using UnityEngine;
using UnityEngine.Android;
using UnityEngine.UI;

public class PhoneCamera : MonoBehaviour
{
    
    bool _camAvailable;
    WebCamTexture _backCam;
    Texture _defaultImage;

    [SerializeField] Camera _UIcam;
    [SerializeField] RawImage _image;
    [SerializeField] AspectRatioFitter _fitter;

    [SerializeField] GameObject _bg;

    [Header("UI")]
    [SerializeField] Button _photoButton;
    [SerializeField] Button _backButton;
    [SerializeField] PhotoTakenShow _showPhotoPrefab;
    [SerializeField] Transform _showPhotoParent;
    [SerializeField] GameObject _inGameUI;

    PhotoTakenShow _activePhotoShow;

    public static event System.Action OnPhotoTaken;


    void Start()
    {
        LookForCam();
    }

    void LookForCam()
    {
        _defaultImage = _image.texture;
        WebCamDevice[] devices = WebCamTexture.devices;

        if (devices.Length == 0)
        {
            Debug.LogError("[PhoneCamera.cs] No Camera detected!");
            _camAvailable = false;
            return;
        }

#if UNITY_EDITOR
        _backCam = new WebCamTexture(devices[0].name, Screen.width, Screen.height);
#else
        for (int i = 0; i < devices.Length; i++)
        {
            if (!devices[i].isFrontFacing)
            {
                _backCam = new WebCamTexture(devices[i].name, Screen.width, Screen.height);
                break;
            }
        }
#endif

        if (_backCam == null)
        {
            Debug.LogError("[PhoneCamera.cs] Unable to find back camera!");
        }

        _camAvailable = true;
    }

    void Update()
    {
        if (!_camAvailable || !_backCam.isPlaying)
            return;

        _image.rectTransform.sizeDelta = new Vector2(Screen.width/2, Screen.height);
        _fitter.aspectRatio = (float)_backCam.width / (float)_backCam.height;

        float scaleY = _backCam.videoVerticallyMirrored ? -1f : 1f;
        _image.rectTransform.localScale = new(1f, scaleY, 1f);

        int orient = -_backCam.videoRotationAngle;
        _image.rectTransform.localEulerAngles = new(0, 0, orient);

        if (Input.GetKeyDown(KeyCode.Escape))
            TurnOffCam();
    }

    void OnEnable()
    {
        _backButton.onClick.AddListener(TurnOffCam);
        _photoButton.onClick.AddListener(TakePhoto);
    }

    void OnDisable()
    {
        _backButton.onClick.RemoveListener(TurnOffCam);
        _photoButton.onClick.RemoveListener(TakePhoto);
    }

    public void TurnOnCam()
    {
        StartCoroutine(RequestCameraAccess());

        if (!Permission.HasUserAuthorizedPermission(Permission.Camera)) 
            return;

        if (_backCam == null)
            LookForCam();
        
        _inGameUI.SetActive(false);
        _backCam.Play();
        _image.texture = _backCam;
        _bg.SetActive(true);
        _photoButton.transform.parent.gameObject.SetActive(true);
        _image.gameObject.SetActive(true);
        _UIcam.gameObject.SetActive(true);
    }

    public void TurnOffCam()
    {
        _inGameUI.SetActive(true);
        _backCam.Stop();
        _image.texture = _defaultImage;
        _bg.SetActive(false);
        _photoButton.transform.parent.gameObject.SetActive(false);
        _image.gameObject.SetActive(false);
        _UIcam.gameObject.SetActive(false);
    }

    void TakePhoto()
    {
        StartCoroutine(TakePhotoCoroutine());
    }

    IEnumerator RequestCameraAccess()
    {
#if UNITY_ANDROID
        // Request camera permission for Android
        if (!Permission.HasUserAuthorizedPermission(Permission.Camera))
        {
            Permission.RequestUserPermission(Permission.Camera);
            while (!Permission.HasUserAuthorizedPermission(Permission.Camera))
            {
                // Wait until permission is enabled
                yield return new WaitForSeconds(1.0f);
            }
        }
#endif
    }

    IEnumerator TakePhotoCoroutine()
    {
        yield return new WaitForEndOfFrame();
        
        int width = _backCam.width;
        int height = _backCam.height;
        RenderTexture activeRenderTexture = new(width, height, 24);
        RenderTexture oldRT = RenderTexture.active;

        RenderTexture oldUICamRenderTexture = _UIcam.targetTexture;
        _UIcam.targetTexture = activeRenderTexture;
        _UIcam.Render();
        
        RenderTexture.active = activeRenderTexture;

        Texture2D photo = new(width, height, TextureFormat.RGB24, false);
        photo.ReadPixels(new Rect(0, 0, width, height), 0, 0);
        photo.Apply();

        _UIcam.targetTexture = oldUICamRenderTexture;
        RenderTexture.active = oldRT;
        activeRenderTexture.Release();

        _activePhotoShow = Instantiate(_showPhotoPrefab, _showPhotoParent);
        _activePhotoShow.Init(photo);
        _activePhotoShow.OnKeepImage += CheckSaveImage;
    }

    void CheckSaveImage(bool save, string title)
    {
        _activePhotoShow.OnKeepImage -= CheckSaveImage;

        if (save)
            SaveImage(title);
        else
            Destroy(_activePhotoShow.gameObject);
    }

    void SaveImage(string title)
    {
        StartCoroutine(RequestStorageAccess(title));

        if (!Permission.HasUserAuthorizedPermission(Permission.Camera))
            return; 

        string saveName = SaveSystem.SaveImage(_activePhotoShow.PhotoTexture.EncodeToPNG(), title);
        // GameManager.Instance.AddPhoto(new(saveName, saveName, GameManager.Instance.CurLocation, GameManager.Instance.CurStickerID));
#if UNITY_EDITOR
        AssetDatabase.Refresh();
#endif

        TurnOffCam();
        Destroy(_activePhotoShow.gameObject);
        _activePhotoShow = null;

        OnPhotoTaken?.Invoke();
    }

    IEnumerator RequestStorageAccess(string title)
    {
#if UNITY_ANDROID
        // Request camera permission for Android
        if (!Permission.HasUserAuthorizedPermission(Permission.ExternalStorageWrite))
        {
            Permission.RequestUserPermission(Permission.ExternalStorageWrite);
            while (!Permission.HasUserAuthorizedPermission(Permission.ExternalStorageWrite))
            {
                // Wait until permission is enabled
                yield return new WaitForSeconds(1.0f);
            }
            SaveImage(title);
        }
#endif
    }

}
```

Next, we need to create the prefab that is responsible for displaying the photo that was just taken, called PhotoTakenShow and carrying a script of the same name. It has the following children:

* BG (black image stretching the screen)
* ShowPhoto
    * Photo (Raw Image)
    * Edit (Button)
    * Repeat (Button)
* EditPhoto
    * Photo (Raw Image)
    * StickerSelection (Grid Layout with all Stickers, which are objects with the Button component; the _On Click_ of each Sticker should call _PhotoTakenShow.SaveCurrentSticker_, with its ID assigned)
    * Title InputField
    * Save (Button)

The layout could look, for example, like this:

![image](https://github.com/user-attachments/assets/de8bd2ac-59e1-4526-8fb7-c232d9c0f2e4)

And it should hold this script:

```
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class PhotoTakenShow : MonoBehaviour
{
    [SerializeField] RawImage _photo;
    [SerializeField] RawImage _photo_Edit;
    [SerializeField] Button _editPhotoButton;
    [SerializeField] GameObject _editPhotoPanel;
    [SerializeField] GameObject _showPhotoPanel;
    [SerializeField] Button _saveButton;
    [SerializeField] Button _cancelButton;
    
    [SerializeField] Button[] _stickerButtons;
    [SerializeField] TMP_InputField _titleInputField;

    Texture2D _texture;
    public Texture2D PhotoTexture => _texture;

    public event System.Action<bool, string> OnKeepImage;

    public void Init(Texture2D texture2D)
    {
        _texture = texture2D;
        _photo.texture = texture2D;
        _photo_Edit.texture = texture2D;
        // _photo.SetNativeSize();
        _editPhotoButton.onClick.AddListener(EditPhotoData);
        _cancelButton.onClick.AddListener(CancelImage);
        _saveButton.onClick.AddListener(SaveImage);
    }

    void SaveImage()
    {
        _editPhotoPanel.SetActive(false);
        _showPhotoPanel.SetActive(true);
        OnKeepImage?.Invoke(true, _titleInputField.text == "" ? "Mushroom" : _titleInputField.text);
    }

    void CancelImage() => OnKeepImage?.Invoke(false, "");

    void EditPhotoData()
    {
        _editPhotoPanel.SetActive(true);
        _showPhotoPanel.SetActive(false);
    }
}
```

The _PhotoTakenShow_ prefab should now be referenced by the _PhoneCamera_ script. The _Show Photo Parent_ can be the _Camera UI_.

Now, taking pictures should be possible without problems!

## Saving Photos and Other Data

Taking photos is great, but we also want to actually save them. This is done with our GameManager, which is then also responsible for connecting single logic parts, and the save system.

First, let’s create the _FileManager_ script, which will handle saving images and files to the device’s internal storage:

```
using System;
using System.IO;
using System.Runtime.Serialization.Formatters.Binary;
using UnityEngine;

public class FileManager
{
    #region File Handling
    public static bool WriteToFile(string fileName, string directory, object data)
    {
        string fullPath = GetFullPath(fileName, directory);

        try
        {
            using (FileStream stream = File.Open(fullPath, FileMode.Create))
            {
                var formatter = new BinaryFormatter();
                formatter.Serialize(stream, data);
            }

            return true;
        }
        catch (Exception e)
        {
            Debug.LogError($"[FileManager] Failed to write to {fullPath} with exception {e}");
            return false;
        }
    }

    public static bool LoadFromFile(string fileName, string directory, out object result)
    {
        string fullPath = GetFullPath(fileName, directory);

        try
        {
            using (FileStream stream = File.Open(fullPath, FileMode.Open))
            {
                var formatter = new BinaryFormatter();
                result = formatter.Deserialize(stream);
            }

            return true;
        }
        catch (Exception e)
        {
            Debug.LogError($"[FileManager] Failed to read from {fullPath} with exception {e}");
            result = null;
            return false;
        }
    }

    public static bool MoveFile(string fileName, string oldDirectory, string newFileName, string newDirectory)
    {
        string fullPath = GetFullPath(fileName, oldDirectory);
        string newFullPath = GetFullPath(newFileName, newDirectory);

        try
        {
            DeleteFile(oldDirectory, newFullPath);
            File.Move(fullPath, newFullPath);
        }
        catch (Exception e)
        {
            Debug.LogError($"[FileManager] Failed to move file from {fullPath} to {newFullPath} with exection {e}");
            return false;
        }

        return true;
    }

    public static bool DeleteFile(string fileName, string directory)
    {
        string fullPath = GetFullPath(fileName, directory);

        try
        {
            if (File.Exists(fullPath))
            {
                File.Delete(fullPath);
                return true;
            }
            else
            {
                Debug.LogWarning($"[FileManager] Unable to delete file {fullPath} because it does not exist!");
            }
        }
        catch (Exception e)
        {
            Debug.LogError($"[FileManager] Unable to delete file {fullPath} with exeption {e}");
        }

        return false;
    }
    #endregion

    #region Directory Handling
    public static bool CreateDirectory(string path)
    {
        if (!Directory.Exists(path))
        {
            Directory.CreateDirectory(path);
            return true;
        }

        Debug.LogWarning($"[FileManager] Directory {path} already exists!");
        return false;
    }
    #endregion

    #region Checkers
    public static bool FileExists(string fileName, string directory)
    {
        return File.Exists(GetFullPath(fileName, directory));
    }

    public static bool DirectoryExists(string path)
    {
        return Directory.Exists(path);
    }
    #endregion

    #region Helpers
    public static string GetFullPath(string fileName, string directory)
    {
        if (string.IsNullOrEmpty(directory))
        {
            throw new Exception("[FileManager] The directory field cannot be null!");
        }

        if (!Directory.Exists(directory))
        {
            Directory.CreateDirectory(directory);
            Debug.Log($"[FileManager] Since the directory '{directory}' did not exist, it was created.");
        }

        return Path.Combine(directory, fileName);
    }
    #endregion
}
```

And then we need the script that handles the saving in general, our _SaveSystem_:

```
using System.IO;
using UnityEngine;

public static class SaveSystem
{

    public static void SaveGameData<T>(T data, string dataName)
    {
        string directory = GetDirectory();
        string fileName = dataName + ".data";
        
        FileManager.WriteToFile(fileName, directory, JsonUtility.ToJson(data));
        Debug.Log($"[SaveSystem] Saved File {fileName} to path {FileManager.GetFullPath(fileName, directory)}");
    }

    public static T LoadGameData<T>(string dataName)
    {
        string directory = GetDirectory();
        string fileName = dataName + ".data";

        object data = null;
        if (File.Exists(FileManager.GetFullPath(fileName, directory)))
        {
            FileManager.LoadFromFile(fileName, directory, out data);
            Debug.Log($"[SaveSystem] Loading File {fileName} from path {FileManager.GetFullPath(fileName, directory)}");
            return JsonUtility.FromJson<T>(data as string);
        }
        else
        {
            Debug.Log("[SaveSystem] File doesn't exist yet!");
            return default;
        }
    }

    public static string SaveImage(byte[] image, string imageName)
    {            
        string directory = $"{GetDirectory()}{Path.DirectorySeparatorChar}MushroomPhotos";
        Directory.CreateDirectory(directory);
        string path = $"{directory}{Path.DirectorySeparatorChar}{imageName}.png";

        int i = 0;
        while (File.Exists(path))
        {
            i++;
            path = GetDirectory() + Path.DirectorySeparatorChar + "MushroomPhotos" + Path.DirectorySeparatorChar + imageName + "_" + i + ".png";
        }

        File.WriteAllBytes(path, image);
        Debug.Log($"[SaveSystem] Saved Image {imageName} to path {path}");

        return imageName + (i > 0 ? ("_" + i) : "");
    }

    public static byte[] LoadImage(string imageName)
    {
        string path = $"{GetDirectory()}{Path.DirectorySeparatorChar}MushroomPhotos{Path.DirectorySeparatorChar}{imageName}.png";

        if (File.Exists(path))
        {
            return File.ReadAllBytes(path);
        }
        else
        {
            Debug.Log("[SaveSystem] Image doesn't exist yet!");
            return default;
        }
    }

    private static string GetDirectory() {
#if UNITY_EDITOR
        string directory = Application.dataPath + Path.DirectorySeparatorChar + "SaveData";
#else
        string directory = Application.persistentDataPath;
#endif

        return directory;
    }

}
```

To be able to save the images that we take, we need to create a class that holds all of the necessary data, called _Photo_:

```
using System;
using UnityEngine;
using Niantic.Lightship.Maps.Core.Coordinates;

[Serializable]
public class Photo
{
    
    [SerializeField] string _photoSaveName;
    [SerializeField] string _name;
    [SerializeField] double _locationLong;
    [SerializeField] double _locationLat;
    [SerializeField] int _stickerId;

    public string SavePath => _photoSaveName;
    public string PhotoName => _name;
    public (double, double) LocationLatLong => (_locationLat, _locationLong);
    public int StickerId => _stickerId;

    public Photo(string photoSavePath, string name, LatLng locationLatLong, int stickerId)
    {
        _photoSaveName = photoSavePath;
        _name = name;
        _locationLat = locationLatLong.Latitude;
        _locationLong = locationLatLong.Longitude;
        _stickerId = stickerId;
    }

}
```

For handling the logic that comes with saving images, as well as other save data, we need to create a class that holds all our data. For this, we’re using a _Scriptable Object_, since sharing the save data between multiple scripts is made easier like this, and call it _SaveDataSO_. This script holds two classes, because Scriptable Objects are not Serializable, which requires us to create a second class, which we will use for serializing and saving into files.

```
using System;
using System.Collections.Generic;
using UnityEngine;

[CreateAssetMenu(menuName = "Mushroom-Map/SaveDataSO")]
public class SaveDataSO : ScriptableObject
{
    public List<Photo> AllPhotos;
    public float Xp;
    public int Level = 1;
    public double KmWalked = 0;

    public void AddNewPhoto(Photo photo)
    {
        AllPhotos ??= new();
        AllPhotos.Add(photo);
    }

    public void AddToXp(float xp)
    {
        Xp += xp;
    }

    public void LevelUp()
    {
        Level++;
    }
}


[Serializable]
public class SaveData
{
    [SerializeField] List<Photo> _allPhotos;
    [SerializeField] float _xp;
    [SerializeField] int _level;
    [SerializeField] double _kmWalked;

    public SaveData(SaveDataSO saveDataSO)
    {
        _allPhotos = saveDataSO.AllPhotos;
        _xp = saveDataSO.Xp;
        _level = saveDataSO.Level;
        _kmWalked = saveDataSO.KmWalked;
    }

    public void SetSaveData(ref SaveDataSO saveDataSO)
    {
        saveDataSO.AllPhotos = _allPhotos;
        saveDataSO.Xp = _xp;
        saveDataSO.Level = _level;
        saveDataSO.KmWalked = _kmWalked;
    }

}
```

When this script is created, create a scriptable object instance of it in your project window. You can find it here:

![image](https://github.com/user-attachments/assets/c289ce00-fb4d-411a-997e-d04d5d642b8a)

You do not need to change any values.

The last part of our save system that we need is the GameManager script.

```
using System.Collections.Generic;
using UnityEngine;
using Niantic.Lightship.Maps.Core.Coordinates;
using MushroomMap.Player;

public class GameManager : MonoBehaviour
{

    public static GameManager Instance { get; private set;}
    
    [SerializeField] SaveDataSO _saveDataSO;
    readonly string _saveName = "GameSaveData";
    public LatLng CurLocation;
    public int CurStickerID = 0;

    [SerializeField] LevelsSO _levelsSO;
    [SerializeField] LevelUpPopup _levelsUpPopup;
    [SerializeField] PhotoAlbum _photoAlbum;

    bool _canUpdateXP;

    public event System.Action<float> OnSetLevelXPNormalized;
    public event System.Action<int> OnSetLevel;

    void Awake()
    {
        if (Instance != null && Instance != this)
        {
            Destroy(this);
            return;
        }

        Instance = this;
    }

    void Start()
    {
        _canUpdateXP = false;
        LoadSaveData();
        RuiUtils.Utils.InvokeUtils.Invoke(this, () => _canUpdateXP = true, 3);
    }

    void OnDisable()
    {
        SaveSaveData();
    }

    public void LoadSaveData()
    {
        SaveData data = SaveSystem.LoadGameData<SaveData>(_saveName);

        if (_saveDataSO == null)
        {
            Debug.LogError("Save Data SO not assigned! Can't load data");
            return;
        }

        data?.SetSaveData(ref _saveDataSO);

        if (_saveDataSO.Level == 0)
            _saveDataSO.Level = 1; 

        // UpdateXP(0, false);
    }

    public void SaveSaveData()
    {
        if (_saveDataSO == null)
        {
            Debug.LogError("Save Data SO not assigned! Can't save data");
            return;
        }

        SaveData data = new(_saveDataSO);
        SaveSystem.SaveGameData(data, _saveName);
    }

    public void AddPhoto(Photo photo)
    {
        if (photo == null)
            return;

        _saveDataSO.AddNewPhoto(photo);
        
        SaveSaveData();
        CurStickerID = 0;
    }

    public List<Photo> GetAllPhotos()
    {
        return _saveDataSO.AllPhotos;
    }
}
```

Now, once you make a photo, it should be saved in your storage. While using the Editor, it should be saved in the folder _Assets > SaveData_.

## Displaying all Taken Photos

The last thing missing for our photos now is displaying them! We solved this by creating a photo album, which displays the photos, their names, the chosen sticker, and the latitude and longitude at which they were made.

For this, we use the method _SaveImage_ in the _PhoneCamera_ script which we’ve already added previously. You can now comment in the lines that were still commented out.

Now, we create the photo album itself. You can set this up as you want - we chose to have a book visual with a simple _Scroll View_ and _Vertical Layout Group_. For this, create a child called _“PhotoAlbum”_ as a child to _“UI”_, with the following hierarchy:
* PhotoAlbum (Image background, _PhotoAlbum_ script)
    * Book
    * ScrollView
    * CloseButton (Button, _On Click_ setting the Photo Album as inactive)

Additionally to this,the _OpenPhotoAlbumButton_ should now set the PhotoAlbum active in the _On Click_ method. 
The _PhotoAlbum_ script simply handles the displaying of the saved photos:

```
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class PhotoAlbum : MonoBehaviour
{
    
    [SerializeField] VerticalLayoutGroup _layout;
    [SerializeField] ScrollRect _scrollRect;
    [SerializeField] PhotoDisplay _photoDisplayPrefab;
    [SerializeField] int _photoDisplayHeight;

    [SerializeField] List<Photo> _allPhotos;


    void OnEnable()
    {
        _allPhotos = GameManager.Instance.GetAllPhotos();
        SetupAlbum();
    }

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Escape))
            gameObject.SetActive(false);
    }

    void SetupAlbum()
    {
        ClearGrid();

        foreach (Photo photo in _allPhotos)
        {
            PhotoDisplay photoDisplay = Instantiate(_photoDisplayPrefab, _layout.transform);
            photoDisplay.Init(photo);
        }
    }

    void ClearGrid()
    {
        for (int i = 0; i < _layout.transform.childCount; i++)
        {
            Destroy(_layout.transform.GetChild(i).gameObject);
        }
    }

    public void ScrollToPhoto(int photoId)
    {
        float spacing = _layout.spacing;
        
        Vector2 result = new Vector2(
            0,
            (_photoDisplayHeight + spacing) * photoId
        );
        _scrollRect.content.localPosition = result;
    }

}
```

To be able to display the photos, however, we need another prefab with a script - PhotoDisplay. The prefab can have a hierarchy, like for example the following:
* PhotoDisplay
    * Image
    * Title
    * LocationSticker
        * Location (Text)
        * Sticker (Button)

The script is the following:

```
using TMPro;
using UnityEngine;
using UnityEngine.EventSystems;
using UnityEngine.UI;

public class PhotoDisplay : MonoBehaviour, IPointerClickHandler
{
    
    [SerializeField] RawImage _image;
    [SerializeField] TextMeshProUGUI _name;
    [SerializeField] TextMeshProUGUI _location;
    [SerializeField] private Image _sticker;
    [SerializeField] private Sprite[] _allStickers;

    Photo photo;
    Texture2D _texture;

    public static event System.Action<Photo> OnLookForPhotoOnMap;

    public void Init(Photo photo)
    {
        byte[] bytes = SaveSystem.LoadImage(photo.SavePath);
        Debug.Log("Image bytes " + bytes);

        _texture = new(500, 500);
        _texture.LoadImage(bytes);

        _image.texture = _texture;
        _name.text = photo.PhotoName;
        _location.text = $"Lat, Long:\n({photo.LocationLatLong.Item1:F5}, {photo.LocationLatLong.Item2:F5})";
        _sticker.sprite = _allStickers[photo.StickerId];
    }

    public void OnPointerClick(PointerEventData eventData)
    {
        OnLookForPhotoOnMap?.Invoke(photo);
    }
}
```

The _PhotoDisplay_ prefab should be referenced in the _PhotoAlbum_ script.
Now, displaying all your photos should work just fine!

## Choosing Stickers for Photos

When taking a picture in our application, players are asked if they want to save or retake the picture. This is handled by displaying the “ShowPhoto” Panel. After players select to save the image, the “EditPhoto” Panel is set active which shows the picture with an input field to enter the name for the picture and a sticker selection.

![image](https://github.com/user-attachments/assets/007c7d68-55d7-4a69-a711-4d77ee05b181)

When Players select one of the stickers, the other stickers are darkened to highlight the current selection. This is handled in the “SaveCurrentSticker(int stickerId)” method in the “PhotoTakenShow” script by iterating through all stickers and setting the image color of each unselected button to gray and the selected sticker to white. The id of the current sticker is then saved in the GameManager to persist it for saving the image.

```
public class PhotoTakenShow : MonoBehaviour
{
  //[...]
  [SerializeField] Button[] _stickerButtons;
  //[...]
  public void SaveCurrentSticker(int stickerId)
  {
      for (int i = 0; i < _stickerButtons.Length; i++)
      {
          if (i != stickerId)
          {
              _stickerButtons[i].image.color = Color.gray;
          }
          else
          {
              _stickerButtons[i].image.color = Color.white;
          }
      }
      GameManager.Instance.CurStickerID = stickerId;
  }
}
```

These stickers are also displayed in the album next to the saved location for each image. This functionality is already handled in the PhotoDisplay Script described above.

## Displaying Stickers on the Map

Because we want this application to be a location based album, we want to display the stickers for each image on the top down map.

For this we create a new empty object called “StickerOnMap”. We then add a 2D object _(Right Click Hierarchy > 2D Objects > Sprites > Square)_ as a child and name it “Sticker”. (If you cannot see the options in 2D Objects, make sure you have the 2D Sprite Package installed.) We also add a new Script “StickerOnMap” to this child element. I will go into details about the code in this script in a second.

To make the stickers clickable, we also want to add a Box Collider to the child element. For this we also need to add a “Physics Raycast” component to the camera in the top down scene. We then create a prefab out of this object and remove it from the hierarchy.

![image](https://github.com/user-attachments/assets/31dfd891-c9bf-46af-a9b3-8fd703616aed)

Now to our “StickerOnMap” script. We want to be able to open the album when clicking the stickers on the map. This script will ensure that the album opens to the correct image in the album. In “imageIndex” we save the index of the image corresponding to the current sticker. The “OnPointerClick” method is executed when players click the sticker on the map and calls the “FindPhotoInAlbum” method in the “GameManager” script.

´´´
using System;
using UnityEngine;
using UnityEngine.EventSystems;

public class StickerOnMap : MonoBehaviour, IPointerClickHandler
{
  public int imageIndex;

  public void OnPointerClick(PointerEventData eventData)
  {
      GameManager.Instance.FindPhotoInAlbum(imageIndex); //Open image corresponding to sticker in the album
  }
}
´´´

The “FindPhotoInAlbum” method sets the album active and then calls the “ScrollToPhoto(imageIndex)” method in the “PhotoAlbum” script using the imageIndex as its argument.

```
public class GameManager: MonoBehaviour
{
  //[...]
  [SerializeField] PhotoAlbum _photoAlbum;
  //[...]
  public void FindPhotoInAlbum(int imageIndex)
  {
      _photoAlbum.gameObject.SetActive(true);
      _photoAlbum.GetComponent<PhotoAlbum>().ScrollToPhoto(imageIndex);
  }
}
```

The “ScrollToPhoto(imageIndex)” method uses the current photo index to scroll the VerticalLayoutGroup to the picture corresponding to the clicked sticker. It sums up the height of the “PhotoDisplay” prefab used in the album with the spacing between the images and multiplies that sum with the current photo index. This ensures that the top image displayed in the album will be the selected image.

```
public class PhotoAlbum : MonoBehaviour
{
  //[...]
  [SerializeField] VerticalLayoutGroup _layout;
  [SerializeField] ScrollRect _scrollRect;
  //[...]
  [SerializeField] int _photoDisplayHeight;
  //[...]
  public void ScrollToPhoto(int photoId)
  {
      float spacing = _layout.spacing;
      
      Vector2 result = new Vector2(
          0,
          (_photoDisplayHeight + spacing) * photoId
      );
      _scrollRect.content.localPosition = result;
  }
}
```

For spawning the stickers, we will use one of the Lightship map prefabs called “GameObjectPlacementLayer”. This prefab is used to spawn instances of prefabs on the map with code. We can create our own “GameObjectPlacementLayer” prefab by right clicking in the project window and then navigating to “Create”, then “Maps SDK” > “Map Layer Prefabs” > “GameObject Placement Layer”. We will call this prefab “MapLayerStickers”.

After opening this prefab, we will select our “StickerOnMap” prefab from before. We set the height offset to ensure the stickers are displayed on top of any buildings but below the player icon which we will add later. We want to scale our stickers with the map radius to ensure they are also visible when the map is zoomed out. The scaling for the icon is handled with the “Relative Scale”, “Minimum Scale”, and “Maximum Scale” values. These values will depend on the size of your stickers, so play around with the values until the result works for you.

![image](https://github.com/user-attachments/assets/15a5cd8d-1d03-4ee6-8001-04e775e95e96)

To spawn the stickers, we implement a new method “PlaceStickers” in the “PlayerLocationController” script. This method iterates through all saved images and places a sticker for each sticker based on its saved location and “stickerId” (type of sticker). The function also sets the imageIndex for every instantiated sticker, to ensure that they lead to the correct image. This method is only called in the “Start” method and cannot handle adding new stickers while in the top down scene.

```
public class PlayerLocationController : MonoBehaviour
{
  [SerializeField]
  private LightshipMapView _lightshipMapView;
  //[...]
  [SerializeField]
  private Camera _camera;
  //[...]
  [SerializeField] private LayerGameObjectPlacement _stickerSpawner = null;
  [SerializeField] private Sprite[] stickers;
  //[...]        
  private List<PooledObject<GameObject>> _objectPool
  //[...]
  private void Start()
  {
      //[...]
      PlaceStickers();
      //[...]
  }
  //[...]
  private void PlaceStickers()
  {
      if (_stickerSpawner is null) return;
      List<Photo> allPhotos = GameManager.Instance.GetAllPhotos();
      int index = 0;
      foreach (Photo photo in allPhotos)
      {
          LatLng photoLoc = new LatLng(photo.LocationLatLong.Item1, photo.LocationLatLong.Item2);
          if (photo.LocationLatLong.Item1 == 0 && photo.LocationLatLong.Item2 == 0)
          {
              photoLoc = new LatLng(48.36656951904297, 14.516153335571289);
          }
          Vector3 location = _lightshipMapView.LatLngToScene(photoLoc);
          Vector3 cameraForward = _camera.transform.forward;
          Vector3 forward = new Vector3(cameraForward.x, 0f, cameraForward.z).normalized;
          Quaternion rotation = Quaternion.LookRotation(forward);
          
          PooledObject<GameObject> placedInstance = _stickerSpawner.PlaceInstance(location, rotation);;
          _objectPool.Add(placedInstance);
          GameObject[] allCurStickers = GameObject.FindGameObjectsWithTag("Sticker");
          GameObject curSticker = allCurStickers[allCurStickers.Length - 1];
          curSticker.GetComponentInChildren<SpriteRenderer>().sprite = stickers[photo.StickerId];
          curSticker.GetComponentInChildren<StickerOnMap>().imageIndex = index;
          index++;
      }
  }
}
```

To handle adding stickers for new pictures while still in the top down scene, we implement the “PlaceNewSticker” method. The spawning of the sticker works very similarly to the “PlaceStickers” method, but instead of iterating through all images, it only uses the data of the most recent picture. This method is subscribed to the “OnPhotoTaken” event and will be called every time this event is triggered.

```
public class PlayerLocationController : MonoBehaviour
{
  [SerializeField]
  private LightshipMapView _lightshipMapView;
  //[...]
  [SerializeField]
  private Camera _camera;
  //[...]
  [SerializeField] private LayerGameObjectPlacement _stickerSpawner = null;
  [SerializeField] private Sprite[] stickers;
  //[...]
  private List<PooledObject<GameObject>> _objectPool 
  //[...]
  private void Start()
  {
      //[...]
      PlaceStickers();
      //[...]
      PhoneCamera.OnPhotoTaken += PlaceNewSticker;
  }


  private void OnDestroy()
  {
      PhoneCamera.OnPhotoTaken -= PlaceNewSticker;
      //[...]
  }
  //[...]
  private void PlaceNewSticker()
  {
      if (_stickerSpawner is null) return;
      Photo newestPhoto = GameManager.Instance.GetAllPhotos()[^1];
      LatLng photoLoc = new LatLng(newestPhoto.LocationLatLong.Item1, newestPhoto.LocationLatLong.Item2);
      if (newestPhoto.LocationLatLong.Item1 == 0 && newestPhoto.LocationLatLong.Item2 == 0)
      {
          photoLoc = new LatLng(48.36656951904297, 14.516153335571289);
      }
      Vector3 location = _lightshipMapView.LatLngToScene(photoLoc);
      Vector3 cameraForward = _camera.transform.forward;
      Vector3 forward = new Vector3(cameraForward.x, 0f, cameraForward.z).normalized;
      Quaternion rotation = Quaternion.LookRotation(forward);
      
      PooledObject<GameObject> placedInstance = _stickerSpawner.PlaceInstance(location, rotation);
      _objectPool.Add(placedInstance);
      GameObject curSticker = GameObject.FindGameObjectsWithTag("Sticker")[^1];
      curSticker.GetComponentInChildren<SpriteRenderer>().sprite = stickers[newestPhoto.StickerId];
      curSticker.GetComponentInChildren<StickerOnMap>().imageIndex = GameManager.Instance.GetAllPhotos().Count -1;
  }
}
```

The location and “stickerId” needed in both the “PlaceStickers” method and “PlaceNewSticker” method are saved for every picture. The “SaveImage” method in “PhoneCamera” accesses the selected sticker and current location saved in “GameManager” and creates a new “Photo” object with them. The current location is set in the “UpdateGpsLocation” and in the “UpdateMapViewPosition” method in the “PlayerLocationController” script. This ensures that the location saved in the GameManager always corresponds to the latest GPS location.

The “MapLayerSticker” prefab now needs to be connected to our top down scene. For this, we are adding the prefab into the hierarchy and then connecting this object to the “Sticker Spawner” field in the “PlayerLocationController” script on the “Player” prefab. We also add all our sticker sprites into the “Stickers” array. This array will be used to switch out the sticker sprite for every spawned sticker. We also add the “MapLayerSticker” prefab as an additional “Map Layer” on the “LightshipMap” prefab.

![image](https://github.com/user-attachments/assets/2b18fa80-6988-4aa0-ba93-bf21f5853607)
![image](https://github.com/user-attachments/assets/c5c2ae36-8403-4a3d-8e3e-71b67e1ebb58)

## Displaying the Player Icon on the Map

The player icon should be displayed at the current GPS location of the player in the top-down map.

We create a new 2D object (Right Click Hierarchie > 2D Objects > Sprites > Square) and name it “PlayerOnMap”. We then select the image we want to use as the player icon in the field “Sprite” in the SpriteRenderer. (If you cannot see the options in 2D Objects, make sure you have the 2D Sprite Package installed.) We then create a prefab out of this object and remove it from the hierarchy.

To spawn this icon, we are using the “GameObjectPlacementLayer” prefab mentioned in the last step. Follow the same steps to create a new “GameObjectPlacementLayer” prefab and call it “MapLayerPlayer”. Here, we select our PlayerIcon Prefab as the prefab and set the height offset to 25 to ensure the Icon doesn’t intersect with the buildings on the map. We also want the icon to scale with the radius of the map, to ensure the icon is still visible when we zoom out of the map. The scaling for the icon is handled with the “Relative Scale”, “Minimum Scale”, and “Maximum Scale” values. Play around with these values until you find ones that work for your selected sprite.

![image](https://github.com/user-attachments/assets/2dbe6111-083d-402a-aca0-d23d36f42204)

To spawn the icon, we added a new method “PlacePlayerIcon(LatLng playerLocation)” to the “PlayerLocationController” script. The method works very similarly to our “PlaceStickers” method. The parameter “playerLocation” is the latitude and longitude of the player’s current GPS signal. The first line again in this method ensures that the walkable map can still use the same script as the top down map without displaying the icon and stickers. We then call the “LatLngToScene” method to get the current scene transformation data for the player location. Next we check if the playerIcon is already getting displayed. If this is the case, we change the position of the icon. Otherwise we place a new instance of the icon with the “PlaceInstance” method.

This method is called in the “Start” method to place the player icon at the map origin when opening the top down map. To update the player location later while using the app, the method is called in the “UpdatePlayerLocation” method. The “UpdatePlayerLocation” method has one parameter which is the current latitude and longitude of the player which is also used as the argument when calling the “PlacePlayerIcon” method.

```
public class PlayerLocationController : MonoBehaviour
{
  [SerializeField]
  private LightshipMapView _lightshipMapView;
  //[...]
  [SerializeField]
  private Camera _camera;
  //[...]
  private double _lastGpsUpdateTime;
  private Vector3 _targetMapPosition;
  //[...]
  [SerializeField] private LayerGameObjectPlacement _playerIconSpawner = null;
  //[...]
  private List<PooledObject<GameObject>> _objectPool 
  //[...]
  private void Start()
  {
      //[...]
      PlacePlayerIcon(_lightshipMapView.MapOrigin);
      //[...]
  }
  //[...]
  private void PlacePlayerIcon(LatLng playerLocation)
  {
      if (_playerIconSpawner is null) return;
      
      Vector3 location = _lightshipMapView.LatLngToScene(playerLocation);
      
      GameObject playerIcon = GameObject.FindGameObjectWithTag("PlayerIcon");
      if (playerIcon is not null) //Move the icon if it already exists
      {
          playerIcon.transform.position = location;
          playerIcon.transform.Translate(0,22,0);
      }
      else //spawn the PlayerIcon
      {
          Vector3 cameraForward = _camera.transform.forward;
          Vector3 forward = new Vector3(cameraForward.x, 0f, cameraForward.z).normalized;
          Quaternion rotation = Quaternion.LookRotation(forward);
          _playerIconSpawner.PlaceInstance(location, rotation);
      }
  }
  //[...]
  private void UpdatePlayerLocation(in LatLng location)
  {
      //[...]
      //Update the Player Icon
      if (_targetMapPosition != _currentMapPosition)
      {
          PlacePlayerIcon(location);
      }
  }
}
```

The “MapLayerPlayer” prefab now needs to be connected to our top down scene. For this we are adding the prefab into the hierarchy and then connecting this object to the “Player Icon Spawner” field in the “PlayerLocationController” script on the “Player” prefab. We also add the prefab as an additional “Map Layer” on the “LightshipMap” prefab.

![image](https://github.com/user-attachments/assets/1c35fe8a-ae82-4a21-a6f2-01a0fb14cfd7)

## Leveling Up

Last but not least, we also added a small leveling feature. When players walk a distance and/or take photos of mushrooms, they earn _experience points (xp)_, which can advance their levels. In our app, there are 11 levels in total, with every single one having a fitting name - after the last level, the name will always stay the same while the levels will still increase.

For this, we create a Scriptable Object script called _LevelsSO_, which saves the levels and also calculates level ups dependent on the set levels:

```
using System;
using UnityEngine;

[CreateAssetMenu(menuName = "Mushroom-Map/LevelsSO")]
public class LevelsSO : ScriptableObject
{
    
    [SerializeField] Level[] _allLevels;

    public (int, float) CalculateNewLevel(float currentXP, int currentLevel)
    {
        if (currentLevel+1 >= _allLevels.Length)
        {
            float minXP = _allLevels[^1].MinXP * (currentLevel+2 - _allLevels.Length);
            if (currentXP >= minXP)
                return (currentLevel+1, Normalize(currentXP, minXP, minXP+_allLevels[^1].MinXP));
            else
                return (currentLevel, Normalize(currentXP, minXP-_allLevels[^1].MinXP, minXP));
        }
        
        if (currentXP >= _allLevels[currentLevel].MinXP)
        {
            return (currentLevel+1, Normalize(currentXP, _allLevels[currentLevel].MinXP, _allLevels[currentLevel+1].MinXP));
        }

        return (currentLevel, Normalize(currentXP, _allLevels[currentLevel-1].MinXP, _allLevels[currentLevel].MinXP));
    }

    float Normalize(float currentXP, float minXP, float maxXP)
    {
        return (currentXP - minXP) / (maxXP - minXP);
    }

    public string GetName(int level) => level < _allLevels.Length ? _allLevels[level-1].Name : _allLevels[^1].Name;


    [Serializable]
    public class Level
    {
        public int MinXP;
        public string Name;
    }
}
```

And we set values like for example the following:

![image](https://github.com/user-attachments/assets/ffd8ce52-4be7-4efe-aca8-702784f4dc76)

Our _SaveDataSO_ already holds all of the information that we need to create this system. Let’s first, then, modify the _PlayerLocationController_, in which we add a new event
```
public static event System.Action<float, bool> OnDistanceWalked;
```
and call this event in the Update method by adding this at the very end:
```
if (movementDistance > 0)
    OnDistanceWalked?.Invoke(movementDistance, true);
```

We will then subscribe to this event in the _GameManager_. First, let’s add these two methods in the _GameManager_:

```
    public void UpdateXP(float movementDistance, bool actuallyWalked)
    {
        if (!_canUpdateXP && movementDistance > 0)
            return;

        int currLevel = _saveDataSO.Level;
        _saveDataSO.AddToXp(movementDistance);
        if (actuallyWalked)
            _saveDataSO.KmWalked += (double)movementDistance/1000;

        (int, float) newLevel = _levelsSO.CalculateNewLevel(_saveDataSO.Xp, _saveDataSO.Level);
        if (newLevel.Item1 > currLevel)
        {
            // Debug.Log("New Level");
            _saveDataSO.LevelUp();
            OnSetLevel?.Invoke(newLevel.Item1);
            _levelsUpPopup.gameObject.SetActive(true);
            SaveSaveData();
        }

        OnSetLevelXPNormalized?.Invoke(newLevel.Item2);
    }

    public void PhotoTaken()
    {
        // Debug.Log("Photo Taken, update xp!");
        UpdateXP(50, false);
    }
```

Then, we can subscribe to these methods:

```
    void OnEnable()
    {
        PlayerLocationController.OnDistanceWalked += UpdateXP;
        PhoneCamera.OnPhotoTaken += PhotoTaken;
    }

    void OnDisable()
    {
        PlayerLocationController.OnDistanceWalked -= UpdateXP;
        PhoneCamera.OnPhotoTaken -= PhotoTaken;

        SaveSaveData();
    }
```

You can also comment out the one line in the _LoadSaveData_ method.

Next, let’s create the display of the level, which also is used as a button to open the profile, as a child of _UI_:
* ProfileButton (Button)
    * Slider (Slider, _ProfileBottle_ script)
    * LevelText
The _ProfileBottle_ script handles the display of the level number and the filling of the slider:

```
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class ProfileBottle : MonoBehaviour
{
    [SerializeField] SaveDataSO _saveDataSO;
    [SerializeField] LevelsSO _levelsSO;
    [SerializeField] Slider _slider;
    [SerializeField] TextMeshProUGUI _level;


    void OnEnable()
    {
        GameManager.Instance.OnSetLevelXPNormalized += SetXPValue;
        GameManager.Instance.OnSetLevel += SetLevel;

        _level.text = _saveDataSO.Level.ToString();
        (int, float) newLevel = _levelsSO.CalculateNewLevel(_saveDataSO.Xp, _saveDataSO.Level);
        _slider.value = newLevel.Item2;
    }

    void OnDisable()
    {
        GameManager.Instance.OnSetLevelXPNormalized -= SetXPValue;
        GameManager.Instance.OnSetLevel -= SetLevel;
    }

    void SetXPValue(float xpNormalized)
    {
        _slider.value = xpNormalized;
    }

    void SetLevel(int level)
    {        
        _level.text = level.ToString();
    }

}
```

Additionally to that, we can also create the Profile view in itself, as a child of _UI_:
* Profile (_Profile_ script)
    * BG (Image stretching the whole screen)
    * LevelTitle
    * XpText
    * PhotoAmountText
    * DistanceWalkedText
    * Bottle (we can reuse the ProfileBottle we already made once here, without the _Button_ component)
    * BackButton (Button)

The _Profile_ script simply handles the displaying of all of the values:

```
using TMPro;
using UnityEngine;

public class Profile : MonoBehaviour
{
    [SerializeField] SaveDataSO _saveDataSO;
    [SerializeField] LevelsSO _allLevels;

    [Space]

    [SerializeField] TextMeshProUGUI _xp;
    [SerializeField] TextMeshProUGUI _levelName;
    [SerializeField] TextMeshProUGUI _photosTaken;
    [SerializeField] TextMeshProUGUI _kmWalked;

    void OnEnable()
    {
        GameManager.Instance.OnSetLevel += SetLevel;

        _xp.text = $"{_saveDataSO.Xp:F0} XP";
        
        _levelName.text = _allLevels.GetName(_saveDataSO.Level);
        _photosTaken.text = $"{_saveDataSO.AllPhotos.Count} Photos Taken";
        _kmWalked.text = $"{_saveDataSO.KmWalked:F2}km Walked";
    }

    void OnDisable()
    {
        GameManager.Instance.OnSetLevel -= SetLevel;
    }
    
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Escape))
            gameObject.SetActive(false);
    }

    void SetLevel(int level)
    {
        _levelName.text = _allLevels.GetName(level);
    }

}
```

The last thing we’re missing is a popup that lets us know that we advanced our level. For this, create another child of _UI_:
* LevelUpPopup (_LevelUpPopup_ script)
    * BG (slightly transparent image stretching the whole screen to block out other input)
    * Popup (Image with background)
        * LevelUp Text
        * Potion (image of the potion fully filled up)
        * TitleText
        * Okay (Button)

The _LevelUpPopup_ script simply handles the display of the new level:

```
using System.Collections;
using System.Collections.Generic;
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class LevelUpPopup : MonoBehaviour
{
    
    [SerializeField] SaveDataSO _saveDataSO;
    [SerializeField] LevelsSO _allLevelsSO;

    [Space]

    [SerializeField] TextMeshProUGUI _levelNumber;
    [SerializeField] TextMeshProUGUI _levelName;
    [SerializeField] Button _okButton;


    void OnEnable()
    {
        _levelName.text = _allLevelsSO.GetName(_saveDataSO.Level);
        _levelNumber.text = _saveDataSO.Level.ToString();
        _okButton.onClick.AddListener(() => gameObject.SetActive(false));
    }

}
```

With all of this set up, the leveling system should be working well now! You can try this out by starting the app and taking a photo or walking around in the editor.

## Build and Play
With everything done, the last thing missing is actually building the project and bringing it onto your phone.

Ensure that the Build Settings match the ones described in the Setup. Now all that’s left is to select a folder for the build. After the build is finished, connect your Android phone to your PC and transfer the built .apk file to a folder on your phone. To install the Mushroom Map app, use a file management app and navigate to the .apk file on your phone. Click the file and install it via a Package Installer.

![image](https://github.com/user-attachments/assets/877840ee-9bed-4b8b-8cdf-dd9ef04eb013)

After the app finishes installing, you can open it like any other app on your phone.

---

# Showcase

Now enjoy your final product. You can take pictures and save them with fun stickers and names in your own geolocation-based picture album. The leveling system additionally motivates the players to explore the world for picture opportunities.

![image](https://github.com/user-attachments/assets/791a1fa4-9e92-4f27-96c0-f34b893c538d)
![image](https://github.com/user-attachments/assets/c4493c14-dee2-4309-9207-14f903d21431)

https://github.com/user-attachments/assets/8fd41b91-1cb4-467b-99e9-3d7ef9994575

---

# Utils

Utils that are used in the Project.

_InvokeUtils_
```
using System.Collections;
using UnityEngine;
using System;

namespace RuiUtils.Utils
{
    public static class InvokeUtils
    {
        public static void Invoke(this MonoBehaviour mb, Action f, float delay)
        {
            mb.StartCoroutine(InvokeRoutine(f, delay));
        }
    
        private static IEnumerator InvokeRoutine(System.Action f, float delay)
        {
            yield return new WaitForSeconds(delay);
            f();
        }
    }
}
```

_SceneAttribute_
```
using UnityEditor;
using UnityEngine;

namespace RuiUtils.Attributes
{
    public class SceneAttribute : PropertyAttribute { }
}

namespace RuiUtils.Attributes
{
    #if UNITY_EDITOR
    [CustomPropertyDrawer(typeof(SceneAttribute))]
    public class SceneDrawer : PropertyDrawer
    {
        public override void OnGUI(Rect position, SerializedProperty property, GUIContent label)
        {
            if (property.propertyType == SerializedPropertyType.String)
            {
                SceneAsset sceneObject = GetSceneObject(property.stringValue);
                Object scene = EditorGUI.ObjectField(position, label, sceneObject, typeof(SceneAsset), true);
                if (scene == null)
                    property.stringValue = "";
                else if (scene.name != property.stringValue)
                {
                    SceneAsset sceneObj = GetSceneObject(scene.name);
                    if (sceneObj == null)
                        Debug.LogWarning("The scene " + scene.name + " cannot be used. To use this scene add it to the build settings for the project");
                    else
                        property.stringValue = scene.name;
                }
            }
            else
                EditorGUI.LabelField(position, label.text, "Use [Scene] with strings.");
        }

        protected SceneAsset GetSceneObject(string sceneObjectName)
        {
            if (string.IsNullOrEmpty(sceneObjectName))
                return null;

            foreach (var editorScene in EditorBuildSettings.scenes)
            {
                if (editorScene.path.IndexOf(sceneObjectName) != -1)
                    return AssetDatabase.LoadAssetAtPath(editorScene.path, typeof(SceneAsset)) as SceneAsset;
            }
            Debug.LogWarning("Scene [" + sceneObjectName + "] cannot be used. Add this scene to the 'Scenes in the Build' in build settings.");
            return null;
        }
    }
    #endif
}
```