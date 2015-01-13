**NOTE:** For testing purposes, this code only uploads ONE file. The logic holds for any number of files though.

The following **JavaScript / jQuery** code is available:

```
function getFileDetails() {
            var courseId = $('#courseId').val();
            var fileId = $('#fileId').val();
            if (!courseId || !fileId) {
                return;
            }

            var headers = new Array();
            headers["SessionId"] = sessionId;
            headers["contentType"] = 'application/json; charset=utf-8';

            $.ajax(
            {
                url: "api/Courses/" + courseId + "/Files/Get/" + fileId,
                headers: headers,
                type: 'GET',
                success: function (data) {
                    $('#FileName').val(data.FileName);
                    $('#Extension').val(data.Extension);
                    $('#EntityId').val(data.Id);
                }
            });
        }

 $('#Upload').click(function(e) {
                e.preventDefault();

                var courseId = $('#courseId').val();
                var fileId = $('#fileId').val();
                if (!courseId || !fileId) {
                    return;
                }

                var headers = new Array();
                headers["SessionId"] = sessionId;

                var formData = new FormData();
                var opmlFile = $('#fileInput').get(0).files;

                var files = [];
                files.push({ 'Id': $('#fileId').val(), 'OriginalFileName': opmlFile[0].name, 'FileName': $('#FileName').val(), 'Extension': $('#Extension').val(), 'EntityId': $('#EntityId').val() });

                formData.append("fileModels", JSON.stringify(files));
                formData.append("File_0", opmlFile[0]);


                $.ajax({
                    url: "api/Courses/" + courseId + "/Submissions/Add/",
                    headers: headers,
                    type: 'POST',
                    data: formData,
                    //data: JSON.stringify(files),
                    cache: false,
                    contentType: false,
                    processData: false,
                    dataType: 'json'
                });
            });
```

Together with this HTML:
```
<div>
        <h3>If file submission, write courseId and file Id</h3>
        <input type="text" width="10" onchange="getFileDetails()" autocomplete="off" placeholder="CourseId" id="courseId" />    
        <input type="file" name="data" id="fileInput" multiple="multiple" />
         
        <form id="fileSubmission">            
            <input type="text" width="10" onchange="getFileDetails()" autocomplete="off" placeholder="FileId"  id="fileId" /> 
            <input type="hidden" id="FileName"/>
            <input type="hidden" id="Extension"/>
            <input type="hidden" id="EntityId"/>
            <br /><br />
            <input type="submit" id="Upload" value="Upload" />
        </form>
    </div>
```