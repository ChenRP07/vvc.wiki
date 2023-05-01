# Module IO
## [Homepage](https://github.com/ChenRP07/vvc/wiki)
## This module is designed to load and save .ply format point cloud.
## `namespace io`

* [LoadColorPlyFile](https://github.com/ChenRP07/vvc/wiki/IO#loadcolorplyfile)
* [SaveColorPlyFile](https://github.com/ChenRP07/vvc/wiki/IO#savecolorplyfile)
* [SaveUniqueColorPlyFile](https://github.com/ChenRP07/vvc/wiki/IO#saveuniquecolorplyfile)
* [LoadPatch](https://github.com/ChenRP07/vvc/wiki/IO#loadpatch)
* [SavePatch](https://github.com/ChenRP07/vvc/wiki/IO#savepatch)
* [LoadSlice](https://github.com/ChenRP07/vvc/wiki/IO#loadslice)
* [SaveSlice](https://github.com/ChenRP07/vvc/wiki/IO#saveslice)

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
### params
* `const std::string& file_name`
* `pcl::PointCloud<pcl::PointXYZRGB>::Ptr point_cloud`
* `bool binary_mode = false`
### return
* `void`

Save a point cloud to a PLY file named `file_name`, the point cloud is saved in `point_cloud`, `binary_mode` control the writing format, `true` for binary and `false` for ascii, `false` by default.<br>
`file_name` must be *.ply and file must follow PLY format, otherwise throw an `WRONG_FILE_FORMAT` exception. `point_cloud` must not be `nullptr`, otherwise throw an `EMPTY_POINT_CLOUD` exception.It may throw `FILE_NOT_EXIST/PERMISSION_DENIED/UNEXPECTED_FILE_ERROR/FILE_WRITE_ERROR/EMPTY_POINT_CLOUD`, too.