# Module IO
## [Homepage](https://github.com/ChenRP07/vvc/wiki)
## This module is designed to load and save .ply format point cloud.
## `namespace io`

* [LoadColorPlyFile](https://github.com/ChenRP07/vvc/wiki/IO#void-loadcolorplyfile)
* [SaveColorPlyFile]
* [SaveUniqueColorPlyFile]
* [LoadPatch]
* [SavePatch]
* [LoadSlice]
* [SaveSlice]

## `LoadColorPlyFile`
### params
* `const std::string& file_name`
* `pcl::PointCloud<pcl::PointXYZRGB>::Ptr point_cloud`
### return
* `void`
Load a point cloud from a PLY file named `file_name`, the point cloud is saved in `point_cloud`.<br>
`file_name` must be *.ply and file must follow PLY format, otherwise throw an `WRONG_FILE_FORMAT` exception.
It may throw `FILE_NOT_EXIST/PERMISSION_DENIED/UNEXPECTED_FILE_ERROR/FILE_READ_ERROR/EMPTY_POINT_CLOUD`, too.
## `SaveColorPlyFile`