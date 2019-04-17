thinkphp5.1在上传git图片时报错
显示
/vendor/topthink/think-image/src/image/gif/Encoder.php 
77行左右“未定义数组下标: 0”
解决方式修改这个文件77行左右代码
for ($i = 0; $i < count($this->BUF); $i++) {
            $this->addFrames($i, $GIF_dly[$i]);
        }
为
for ($i = 0; $i < count($this->BUF); $i++) {
            $this->addFrames($i, $GIF_dly[$i]??0);
        }