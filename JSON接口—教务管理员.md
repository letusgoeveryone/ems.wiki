*  `/acdemicdean/addteacher`
   * 新增教师（批量添加入口稍后添加）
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
   * [{"id":1,"sn":"1111","name":"111111","password":null,"sex":null,"avatarid":null,"tel":null,"qq":null,"email":null,"regdate":null,"roleid":null,"collegeid":0}]

*  `/acdemicdean/getallteacher`
   * 列出本学院所有教师
   * 无参数（collegeId学院id从后台取）
   * 返回值json
   * 举例：
   * [{"id":1,"sn":"1111","name":"111111","password":null,"sex":null,"avatarid":null,"tel":null,"qq":null,"email":null,"regdate":null,"roleid":null,"collegeid":0},{"id":2,"sn":"2222","name":"222222","password":null,"sex":null,"avatarid":null,"tel":null,"qq":null,"email":null,"regdate":null,"roleid":null,"collegeid":0}]

*  `/acdemicdean/termcoursemaster`
   * 列出某学院某学期所有课程和负责人信息
   * 参数term（collegeId学院id从后台取）
   * 返回值json
   * 举例：
   * [{"number":"1101","courseName":"数据结构","sn":"111","teaName":"王老师"},{"number":"1101","courseName":"数据结构","sn":"111","teaName":"王老师"}]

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

*  `/acdemicdean/setcourseteacher`
   * 设置某课由谁来教 或 设置某老师教什么课,并设置这门课这位老师下面的班级数
   * 参数term, courseid, teachersn, classnumber（collegeId学院id从后台取, classnumber为-1则不限制）
   * 返回值true,false

*  `/acdemicdean/getcourseteacher`
   * 获取某课由谁来教，有哪些班级
   * 参数term, courseid（collegeId学院id从后台取, classnumber为-1则不限制）
   * 返回值json
   * 举例：
   * [{"sn":"111","teaName":"王老师","className":"软工1班"},{"sn":"111","teaName":"王老师","className":"软工2班"}]

*  `/getcurrentterm`
   * 获取当前学期
   * 无参数
   * 返回值：字符串
   * 举例：201601

*  `/getallterm`
   * 获取所有学期
   * 无参数
   * 返回值：字符串数组
   * 举例：
   * ["201601","201602"]


