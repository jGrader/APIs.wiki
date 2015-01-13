The following **JavaScript / jQuery** code is available:

```
 $('#Upload').click(function(e) {
                e.preventDefault();

                var courseId = $('#courseId').val();
                var fileId = $('#fileId').val();
                if (!courseId || !fileId) {
                    return;
                }

                var headers = new Array();
                headers["SessionId"] = sessionId;
                headers["contentType"] = "application/json; charset=UTF-8";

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