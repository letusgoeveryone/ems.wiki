*  `/acdemicdean/addteacher`
   * 新增本学院教师（批量添加入口稍后添加）
   * 参数sn,name,password
   * 返回值true,false

*  `/acdemicdean/deleteteacher`
   * 删除教师
   * 参数sn
   * 返回值true,false

*  `/acdemicdean/modifyteacher`
   * 重置教师密码为工号
   * 参数sn
   * 返回值true,false

*  `/acdemicdean/findateacher`
   * 通过工号读取教师信息
   * 参数sn
   * 返回值json
   * 举例：
   * [{"id":2,"sn":"222","name":"2222","password":null,"sex":null,"avatarid":null,"tel":null,"qq":null,"email":null,"regdate":null,"roleid":"2","collegeid":0,"college":null}]

*  `/acdemicdean/getallteacher`
   * 列出本学院所有教师
   * 无参数（collegeId学院id从后台取）
   * 返回值json
   * 举例：
   * [{"id":2,"sn":"222","name":"2222","password":null,"sex":null,"avatarid":null,"tel":null,"qq":null,"email":null,"regdate":null,"roleid":"2","collegeid":0,"college":null},{"id":8,"sn":"444","name":"4444","password":null,"sex":null,"avatarid":null,"tel":null,"qq":null,"email":null,"regdate":null,"roleid":"5","collegeid":0,"college":null}]

*  `/acdemicdean/termcoursemaster`
   * 列出某学院某学期所有课程和负责人信息
   * 参数term（collegeId学院id从后台取）
   * 返回值json
   * 举例：
   * [{"id":1,"number":"1101","courseName":"数据结构","sn":"111","teaName":"王老师"},{"id":2,"number":"XXK00001","courseName":"音乐鉴赏","sn":null,"teaName":null}]

*  `/acdemicdean/getcollegecourse`
   * 列出某学院所有课程（包含未开课课程）
   * 无参数（collegeId学院id从后台取）
   * 返回值json
   * 举例：
   * [{"id":1,"number":"1101","courseName":"数据结构","sn":null,"teaName":null},{"id":10,"number":"XXK00001","courseName":"音乐鉴赏","sn":null,"teaName":null}]

*  `/acdemicdean/addcourse`
   * 新增某学院课程（成功会生成courseid，批量添加入口稍后添加）
   * 参数number,name（collegeId学院id从后台取）
   * 返回值true,false


*  `/acdemicdean/deletecourse`
   * 删除某学院课程
   * 参数courseid（collegeId学院id从后台读取）
   * 返回值true,false

*  `/acdemicdean/setcoursemaster`
   * 设置某学期下，（某学院）某课程的课程负责人
   * 参数term, courseid, mastersn（collegeId学院id从后台取）
   * 返回值true,false

*  **`/acdemicdean/setcourseteacher`**> 有更新
   * 设置某课由谁来教 或 设置某老师教什么课,并设置这门课这位老师下面的班级数
   * 参数termcourseid, teachersn, classnumber（termcourseid是通过termcoursemaster中的id获得, classnumber为-1则不限制）
   * 返回值true,false

*  **`/acdemicdean/gettermteacher`**> 有更新
   * 获取某课由谁来教，有哪些班级（termcourseid是通过termcoursemaster中的id获得）
   * 参数termcourseid
   * 返回值json
   * 举例：
   * [{"id":1,"sn":"111","teaName":"王老师","className":"软工1班","classid":1},{"id":2,"sn":"111","teaName":"王老师","className":"软工2班","classid":1}]

*  `/acdemicdean/settermcourse`
   * 新增某学院某学期课程(给学院开课用)
   * 参数teachersn, courseidterm
   * 返回值json
   * 举例：true,false

*  `/getcurrentterm`
   * 获取学院当前学期（collegeId学院id从后台取）
   * 无参数
   * 返回值：字符串
   * 举例：2016-01

*  `/getallterm`
   * 获取所有学期
   * 无参数
   * 返回值：字符串数组
   * 举例：
   * ["2016-01","2016-02"]

*  `/acdemicdean/batchaddcourse（POST）`
   * 批量上传本学院课程
   * 参数[formData]

*  `/acdemicdean/batchaddteacher（POST）`
   * 批量上传本学院教师
   * 参数[formData]

