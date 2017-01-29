*  `/admin/addcollege`
   * 新增学院
   * 参数collegename,collegeterm
   * 返回值true,false

*  `/admin/addteacher`
   * 新增教师
   * 参数sn,name,password,collegeid
   * 返回值true,false

*  `/admin/deleteteacher`
   * 删除教师
   * 参数sn
   * 返回值true,false

*  `/admin/modifyteacher`
   * 重置教师密码为工号
   * 参数sn
   * 返回值true,false

*  `/admin/findateacher`
   * 通过工号读取教师信息
   * 参数sn
   * 返回值json
   * 举例：
   * [{"id":2,"sn":"222","name":"2222","password":null,"sex":null,"avatarid":null,"tel":null,"qq":null,"email":null,"regdate":null,"roleid":"2","collegeid":0,"college":null}]

*  `/admin/getallteacher`
   * 列出所有学院所有教师
   * 无参数
   * 返回值json
   * 举例：
   * [{"id":2,"sn":"222","name":"2222","password":null,"sex":null,"avatarid":null,"tel":null,"qq":null,"email":null,"regdate":null,"roleid":"2","collegeid":0,"college":null},{"id":8,"sn":"444","name":"4444","password":null,"sex":null,"avatarid":null,"tel":null,"qq":null,"email":null,"regdate":null,"roleid":"5","collegeid":0,"college":null}]

*  `/admin/setacdemicdean`
   * 设置教务管理员
   * 参数sn
   * 返回值true,false

*  `/admin/removeacdemicdean`
   * 取消教务管理员
   * 参数sn
   * 返回值true,false
 
*  `/admin/setadmin`
   * 设置系统管理员
   * 参数sn
   * 返回值true,false
 
*  `/admin/removeadmin`
   * 取消系统管理员
   * 参数sn
   * 返回值true,false
 
*  `/admin/getcollegeteacher`
   * 列出某个学院所有教师
   * 参数collegeid
   * 返回值json
   * 举例：
   * [{"id":2,"sn":"222","name":"2222","password":null,"sex":null,"avatarid":null,"tel":null,"qq":null,"email":null,"regdate":null,"roleid":"2","collegeid":0,"college":null},{"id":8,"sn":"444","name":"4444","password":null,"sex":null,"avatarid":null,"tel":null,"qq":null,"email":null,"regdate":null,"roleid":"5","collegeid":0,"college":null}]

*  `/admin/getcollegecourse`
   * 列出某学院所有课程（包含未开课课程）
   * 参数collegeid,term
   * 返回值json
   * 举例：
   * [{"id":1,"name":"软件学院","currterm":"201701"},{"id":2,"name":"文学院","currterm":"201702"},{"id":5,"name":"医学院","currterm":"2016-01"}]


*  `/admin/getcourseteacher`
   * 获取某课由谁来教，有哪些班级
   * 参数term, courseid（collegeId学院id从后台取）
   * 返回值json
   * 举例：
   * [{"id":1,"sn":"111","teaName":"王老师","className":"软工1班","classid":1},{"id":2,"sn":"111","teaName":"王老师","className":"软工2班"},"classid":1]


*  `/getallterm`
   * 获取所有学期
   * 无参数
   * 返回值：字符串数组
   * 举例：
   * ["2016-01","2016-02"]

*  `/admin/getcurrentterm`
   * 获取某学院当前学期
   * 参数collegeid
   * 返回值：字符串
   * 举例：2016-01


*  `/admin/batchaddcollege（POST）`
   * 批量上传学院
   * 参数[formData]

*  `/admin/batchaddteacher（POST）`
   * 批量上传教师
   * 参数[formData]
