在使用ajaxfileupload的过程中,发现上传b.jpg两次的情况下，第二次不会执行，翻了下非坐着的github终于找到了js文件，希望对各位有帮助

js 引用部分：
$('input[type="file"]').AjaxFileUpload({
action: '/activity/appmsg/picUpload',
onComplete: function(filename,json_data) {
alert(typeof(json_data.code));
if(parseInt(json_data.code) == 1){
$("#upload_url").val(json_data.url);
var msg = '文件上传成功!';
$("#uploads_status").html(msg);
}else{
if(json_data.msg == undefined){
json_data.msg = “”;
}
$("#uploads_status").html("文件上传失败!!"+json_data.msg);
}
},
onCancel: function() {
}

});

php 部分
$msg = $info ? ['code'=>1,'url'=>$info] : ['code'=>0 ,'msg'=>'返回为空']; header('Content-Type:text/html; charset=utf-8'); exit(json_encode($data));

提示：输出一定要用text/html，并且json_encode，不然无法接收到回调值