**OpenCV** has a variety of versatile functions on image recognition, matrix calculation and some realms of machine learning. Now let's get started to configurate the running environment on **Visual Studio 2017**.

 ****

### Download the OpenCV 


I choose OpenCV of version 3 here, for many things are changed from 2 and this version makes some sophisticated calculations much easier to be operated.

1. Google directly OpenCV and enter the official website of OpenCV Library or search [https://opencv.org/](https://opencv.org/).

2. Download OpenCV3.4, which is only compatible for x64 instead of x86 and x64 both. After finishing download, double click the "**opencv-3.4.0-vc14_vc15.exe**" in the download directory and extract to a stable location (This location should not be altered later!).

****

### Configurate the Environment Variables

 

1. Open **Computer**, right click the blank area, and choose the **Configuration** of the list.

2. Enter the **Advanced system settings** on the left column.

3. In the **Advanced** tab, click **Environment variables**.

4. In the column of **System variables**, establish a new directory, named `OPENCV3_DIR` and with the path of the **build** directory under your extract file location in the previous step.
e.g. Mine is `C:\WilsonLog\Software\OpenCV\opencv\build`
This provide an opportunity of using shortcut path later in the OS.

5. Again, under the column of **System variables**, find the row named **path**, edit this row. In the edit mode, we new two locations for the OpenCV libs and dlls. New two rows and enter the following codes respectively:

`%OPENCV3_DIR%\x64\vc14\bin` 

`%OPENCV3_DIR%\x64\vc14\lib`

Explanation: **%OPENCV3_DIR%** is the system variable we set in the step 4, so this is the shortcut path we use in the system path.

****

### Make reusable includes and dependencies templates in VS2017

1. Open **Visual Studio 2017** and create a cpp empty project. In the project, create a cpp source file.

2. Seek the **View** in the title line. Find **Property Manager** in **Other Windows**. (If you already have the Property Manager in the Solution Explorer, skip this step)

3. Right click the **Debug | x64** dirctory, choose the **Add New Project Property Sheet...**, and add a new property sheet. You should name the property sheet with a proper name.
e.g. Mine is **OpenCVPropSheet_x64_Debug**

4. Enter the Property Sheet, it bounces out a property window. In that window, we first find the **General** under **C/C++** column. Edit the **Additional Include Directories**. The following codes is added:

`$(OPENCV3_DIR)\include`

Explanation: The name with **$()** surrounded means the path of system variables (we set from the very beginning)

5. In the property window, find the **General** under **Linker** column. Edit the **Additional Library Directories** and add the code:

`$(OPENCV3_DIR)\x64\vc14\lib`

6. In the property window, find the **Input** under **Linker** column. Edit the **Additional Dependencies** and add the following codes: 

`opencv_world340d.lib`

Explanation: the "d" in the "opencv_world340d.lib" means the lib is used under **debug** mode. When later set the release mode, use the **opencv_world340.lib** in the **Additional Dependencies**.

7. Apply all the changes and save the property files. For the **Release | x64**, the basic step is the same, beware to change the **opencv_world340d.lib** to **opencv_world340.lib** in the step 6.

8. Copy these two property file to somewhere in your computer. When next time you want to write the OpenCV project, just right click **Debug | x64** or **Release | x64** in the **Property Manager**, click **Add Existing Property Sheet** and find the saved property sheet only.

****

Good luck and have fun in learning OpenCV!

KLDistance (DrippySummer)
2018/2/12