```xml
<!-- if -->
<if test="xxx!= null"> xxxx </if>
<!-- choose -->
<choose>
    <when test="xxx!= null"> xxx </when>
</choose>
<!-- foreach-->
<foreach item="item" index="index" collection="list" open="(" separator="," close=")">
	#{item}
</foreach>
```