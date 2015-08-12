#以student类为例子构建简单的rest增删改查
##相关类说明
Student类简单定义id，name，age。
StudentController简单实现增删改查
##增加POST
    @ResponseBody 返回类型注解（json or xml）
    @RequestMapping(value = "/addStudent", method = RequestMethod.POST, produces = "application/json; charset=utf-8")
    @ApiOperation(value = "新增学生信息", notes = "增加学生信息", httpMethod = "POST", response = BaseResult.class)
    public BaseResult addStudent(@ApiParam(required = true, name = "studentInfo", value = "学生实体类")
                                 @RequestBody Student studentInfo
    ) {
        LOGGER.debug("过来的学生信息:" + studentInfo.toString());
        System.out.println("输出过来的学生信息:" + studentInfo.toString());
        if (studentInfo == null) {
            return super.buildFailedResultInfo(HttpStatus.OK,"student can't be null"); //调用父类的返回信息的方法
        }
        boolean isSuccess = studentService.addStudent(studentInfo);
        return buildSuccessResultInfo(isSuccess);
    }
##删除DELETE

    @RequestMapping(value = "/student/{id}", method=RequestMethod.DELETE)
    @ApiOperation(value = "根据学生id删除学生信息", httpMethod = "DELETE", notes = "根据学生的id进行删除学生信息")
    public
    @ResponseBody //注解可以放在函数上
    BaseResult deleteStudent(
            @ApiParam(required = true, value = "根据学生id删除学生信息", name = "id")
            @PathVariable("id")int id) {
        LOGGER.debug("学生的信息" + id);
        return buildSuccessResultInfo("success");
    }
##修改PUT
    @RequestMapping(value = "/student", method = RequestMethod.PUT)
    @ApiOperation(value = "更新学生信息", httpMethod = "PUT", notes = "用来更新学生的信息")
    public
    @ResponseBody
    BaseResult updateStudent(
            @ApiParam(required = true, name = "Student", value = "学生实体类")
            @RequestBody Student student
    ) {
        LOGGER.info("传过来的学生信息" + student);
        /**
         * 模拟更新数据
         */
        student.setName("老吴");
        return buildSuccessResultInfo(student);
    }

##查询GET
    @ResponseBody
    @RequestMapping(value = "/student/{id}", method = RequestMethod.GET, produces = "application/json; charset=utf-8")
    @ApiOperation(value = "获取学生信息", httpMethod = "GET", notes = "根据学生id获取学生的信息")
    public BaseResult getStudentById(@ApiParam(required = true, name = "id", value = "student id Integer")
                                     @PathVariable(value = "id") int id) {
        LOGGER.debug("过来的学生ID:" + id);
        Student student = studentService.getStudentById(id);
        return buildSuccessResultInfo(student);
    }