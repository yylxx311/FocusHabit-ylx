 番茄钟App
 一、项目介绍
番茄钟App是基于“番茄工作法”设计的时间管理工具，核心目标是帮助用户拆分工作/学习任务、
专注完成目标并统计时间使用情况。该App遵循“工作25分钟+休息5分钟”的核心节奏，支持自定义时长、
任务分类、专注记录统计等功能，适配移动端（Android）使用场景，界面简洁、操作轻量化，
满足个人高效时间管理的需求。

 项目价值
 解决注意力分散、任务拖延问题，强化时间感知；
 提供数据化的专注记录，帮助用户复盘时间使用效率；
 支持个性化配置，适配不同用户的工作/学习节奏。

 二、项目核心功能
 功能模块        核心能力                                                                 

 基础番茄钟      1. 预设25分钟工作/5分钟休息时长，支持自定义时长；<br>2. 倒计时启停、暂停、重置；<br>3. 计时结束声音/震动提醒； 
 任务管理        1. 任务新增、编辑、删除、标记完成；<br>2. 任务分类（如学习、工作、健身）；<br>3. 关联番茄钟时长到具体任务； 
 数据统计        1. 日/周/月专注时长统计（图表展示）；<br>2. 各任务类别耗时占比；<br>3. 完成番茄钟数量统计；
 个性化设置      1. 提醒音效/震动开关；<br>2. 深色/浅色模式切换；<br>3. 锁屏显示计时界面；
 历史记录        1. 查看过往番茄钟完成记录；<br>2. 按任务/日期筛选记录；<br>3. 导出记录；

 三、项目构建（以Android原生为例）
 整体架构
采用MVVM架构（ModelViewViewModel），解耦界面与业务逻辑，提升可维护性：
 Model层：负责数据处理（本地数据库、SharedPreferences）；
 View层：Activity/Fragment + XML布局，负责界面展示和用户交互；
 ViewModel层：关联View和Model，处理业务逻辑（计时、任务操作、数据统计），生命周期感知。

 模块划分

tomatoclock/
├── app/
│   ├── src/main/
│   │   ├── java/com/tomatoclock/
│   │   │   ├── ui/            界面层（Activity/Fragment/ViewModel）
│   │   │   ├── model/         数据模型（Task/TomatoRecord）
│   │   │   ├── repository/    数据仓库（操作数据库/SP）
│   │   │   ├── utils/         工具类（计时、日期、提醒）
│   │   │   └── App         应用入口
│   │   └── res/
│   │       ├── layout/        XML布局文件
│   │       ├── drawable/      图标/背景资源
│   │       ├── values/        字符串/颜色/尺寸配置
│   │       └── raw/           提醒音效文件
│   └── build.gradle           构建配置
└── gradle/                    gradle依赖配置

 核心流程

1. 用户创建任务 → 选择番茄钟时长 → 启动计时；

2. 计时过程中，ViewModel监听倒计时，实时更新View层界面；

3. 计时结束 → 触发提醒 → 用户确认后，记录该番茄钟到数据库；

4. 统计页面从数据库读取记录，通过图表展示数据。
   四、技术栈选型（Android原生）
   技术类别        选型说明                                                                 
   基础框架        Java（主力语言）+ Android SDK（兼容Android 8.0+）                     
   架构组件        ViewModel + LiveData（数据驱动UI）、Room（本地数据库）、Lifecycle（生命周期管理） 
   界面构建        XML布局（基础界面）+ ConstraintLayout（约束布局）、Material Design（UI风格） 
   计时实现        CountDownTimer（基础倒计时）/ WorkManager（后台计时，避免进程被杀）       
   数据可视化      MPAndroidChart（饼图/柱状图展示统计数据）                                
   工具类          SharedPreferences（存储配置）、MediaPlayer（提醒音效）、Vibrator（震动）  
   构建工具        Gradle、Android Studio                                                  
   五、运行环境要求
   开发环境
   操作系统：Windows；
   IDE：Android Studio；
   JDK：11+；
   Gradle：6.0+；
   模拟器/真机：Android 8.0（API Level 26）及以上。
   运行环境
   设备：Android手机/平板/虚拟机（Android 8.0+）；
   权限：允许“震动”“音频播放”“存储”；
   最低配置：1GB运行内存，剩余存储≥100MB。
   六、运行说明

5. 克隆/下载项目代码到本地；

6. 打开Android Studio，选择“Open Project”导入项目；

7. 等待Gradle同步完成（自动下载依赖）；

8. 连接真机（开启USB调试）或启动模拟器；

9. 点击“Run 'app'”按钮，编译并安装App到设备；

10. 安装完成后，打开App即可测试功能。
    用户侧运行步骤

11. 下载App的APK文件（Android）；

12. Android：允许“安装未知来源应用”，安装APK；

13. 打开App，首次启动引导用户设置基础偏好（如默认时长、提醒方式）；

14. 创建第一个任务，点击“开始”即可使用番茄钟。
    七、XML布局文件功能说明（核心界面）
    
    1. activity_main.xml（主界面/计时界面）
       核心功能：番茄钟核心计时页面，是App的默认启动页。
       xml
       
       <?xml version="1.0" encoding="utf8"?>
       
       <ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
       xmlns:app="http://schemas.android.com/apk/resauto"
       android:layout_width="match_parent"
       android:layout_height="match_parent">
       <! 计时显示（核心控件） >
       <TextView
         android:id="@+id/tv_timer"
         android:layout_width="wrap_content"
         android:layout_height="wrap_content"
         android:textSize="60sp"
         android:text="25:00"
         app:layout_constraintTop_toTopOf="parent"
         app:layout_constraintStart_toStartOf="parent"
         app:layout_constraintEnd_toEndOf="parent"
         app:layout_constraintBottom_toTopOf="@id/btn_control"/>
       <! 任务选择下拉框 >
       <Spinner
         android:id="@+id/spinner_task"
         android:layout_width="200dp"
         android:layout_height="wrap_content"
         app:layout_constraintTop_toBottomOf="@id/tv_timer"
         app:layout_constraintStart_toStartOf="parent"
         app:layout_constraintEnd_toEndOf="parent"/>
       <! 控制按钮组（启动/暂停/重置） >
       <LinearLayout
         android:id="@+id/btn_control"
         android:layout_width="match_parent"
         android:layout_height="wrap_content"
         android:orientation="horizontal"
         android:gravity="center"
         app:layout_constraintTop_toBottomOf="@id/spinner_task"
         app:layout_constraintBottom_toBottomOf="parent">
         <Button
       
             android:id="@+id/btn_start"
             android:layout_width="80dp"
             android:layout_height="40dp"
             android:text="开始"/>
       
         <Button
       
             android:id="@+id/btn_pause"
             android:layout_width="80dp"
             android:layout_height="40dp"
             android:text="暂停"
             android:visibility="gone"/>
       
         <Button
       
             android:id="@+id/btn_reset"
             android:layout_width="80dp"
             android:layout_height="40dp"
             android:text="重置"/>
       
       </LinearLayout>

</ConstraintLayout>

关键控件说明：
 tv_timer：展示当前倒计时（如25:00 → 00:00）；
 spinner_task：选择当前番茄钟关联的任务；
 btn_start/btn_pause/btn_reset：控制计时状态。

2. activity_task_manage.xml（任务管理界面）
   核心功能：新增、编辑、删除任务，展示任务列表。
   xml
   
   <?xml version="1.0" encoding="utf8"?>
   
   <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
   android:layout_width="match_parent"
   android:layout_height="match_parent"
   android:orientation="vertical"
   android:padding="16dp">
   <! 新增任务栏 >
   <LinearLayout
   
       android:layout_width="match_parent"
       android:layout_height="wrap_content"
       android:orientation="horizontal"
       android:marginBottom="16dp">
       
       <EditText
           android:id="@+id/et_task_name"
           android:layout_width="0dp"
           android:layout_height="wrap_content"
           android:layout_weight="1"
           android:hint="输入任务名称"/>
       
       <Button
           android:id="@+id/btn_add_task"
           android:layout_width="wrap_content"
           android:layout_height="wrap_content"
           android:text="添加"/>
   
   </LinearLayout>
   
   <! 任务列表 >
   <RecyclerView
   
       android:id="@+id/rv_task_list"
       android:layout_width="match_parent"
       android:layout_height="match_parent"/>

</LinearLayout>

关键控件说明：
 et_task_name：输入新任务名称；
 btn_add_task：提交新增任务；
 rv_task_list：展示所有任务，支持左滑删除、点击编辑。

3. activity_statistics.xml（统计界面）
   核心功能：展示专注时长、番茄钟数量等统计数据。
   xml
   
   <?xml version="1.0" encoding="utf8"?>
   
   <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
   android:layout_width="match_parent"
   android:layout_height="match_parent"
   android:orientation="vertical"
   android:padding="16dp">
   <! 时间筛选栏 >
   <RadioGroup
   
       android:id="@+id/rg_time_filter"
       android:layout_width="match_parent"
       android:layout_height="wrap_content"
       android:orientation="horizontal">
       
       <RadioButton
           android:id="@+id/rb_day"
           android:layout_width="wrap_content"
           android:layout_height="wrap_content"
           android:text="今日"/>
       
       <RadioButton
           android:id="@+id/rb_week"
           android:layout_width="wrap_content"
           android:layout_height="wrap_content"
           android:text="本周"/>
       
       <RadioButton
           android:id="@+id/rb_month"
           android:layout_width="wrap_content"
           android:layout_height="wrap_content"
           android:text="本月"/>
   
   </RadioGroup>
   
   <! 柱状图（每日专注时长） >
   <com.github.mikephil.charting.charts.BarChart
   
       android:id="@+id/bar_chart"
       android:layout_width="match_parent"
       android:layout_height="200dp"
       android:layout_marginTop="16dp"/>
   
   <! 饼图（任务类别占比） >
   <com.github.mikephil.charting.charts.PieChart
   
       android:id="@+id/pie_chart"
       android:layout_width="match_parent"
       android:layout_height="200dp"
       android:layout_marginTop="16dp"/>
   
   <! 统计汇总文本 >
   <TextView
   
       android:id="@+id/tv_stat_summary"
       android:layout_width="match_parent"
       android:layout_height="wrap_content"
       android:layout_marginTop="16dp"
       android:text="总专注时长：2小时30分钟  完成番茄钟：6个"/>

</LinearLayout>

关键控件说明：
 rg_time_filter：切换日/周/月统计维度；
 bar_chart：展示每日完成的专注时长；
 pie_chart：展示不同任务类别的耗时占比；
 tv_stat_summary：汇总核心统计数据。

4. activity_settings.xml（设置界面）
   核心功能：个性化配置番茄钟参数。
   xml
   
   <?xml version="1.0" encoding="utf8"?>
   
   <ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
   android:layout_width="match_parent"
   android:layout_height="match_parent"
   android:padding="16dp">
   <LinearLayout
   
       android:layout_width="match_parent"
       android:layout_height="wrap_content"
       android:orientation="vertical">
       
       <! 工作时长设置 >
       <LinearLayout
           android:layout_width="match_parent"
           android:layout_height="wrap_content"
           android:orientation="horizontal"
           android:gravity="center_vertical">
       
           <TextView
               android:layout_width="wrap_content"
               android:layout_height="wrap_content"
               android:text="工作时长（分钟）："/>
       
           <EditText
               android:id="@+id/et_work_duration"
               android:layout_width="60dp"
               android:layout_height="wrap_content"
               android:text="25"
               android:inputType="number"/>
       </LinearLayout>
       
       <! 休息时长设置 >
       <LinearLayout
           android:layout_width="match_parent"
           android:layout_height="wrap_content"
           android:orientation="horizontal"
           android:gravity="center_vertical"
           android:layout_marginTop="16dp">
       
           <TextView
               android:layout_width="wrap_content"
               android:layout_height="wrap_content"
               android:text="休息时长（分钟）："/>
       
           <EditText
               android:id="@+id/et_rest_duration"
               android:layout_width="60dp"
               android:layout_height="wrap_content"
               android:text="5"
               android:inputType="number"/>
       </LinearLayout>
       
       <! 提醒设置 >
       <Switch
           android:id="@+id/switch_sound"
           android:layout_width="match_parent"
           android:layout_height="wrap_content"
           android:text="音效提醒"
           android:checked="true"
           android:layout_marginTop="16dp"/>
       
       <Switch
           android:id="@+id/switch_vibrate"
           android:layout_width="match_parent"
           android:layout_height="wrap_content"
           android:text="震动提醒"
           android:checked="true"
           android:layout_marginTop="8dp"/>
       
       <! 主题设置 >
       <RadioGroup
           android:id="@+id/rg_theme"
           android:layout_width="match_parent"
           android:layout_height="wrap_content"
           android:orientation="horizontal"
           android:layout_marginTop="16dp">
       
           <RadioButton
               android:id="@+id/rb_light"
               android:layout_width="wrap_content"
               android:layout_height="wrap_content"
               android:text="浅色主题"
               android:checked="true"/>
       
           <RadioButton
               android:id="@+id/rb_dark"
               android:layout_width="wrap_content"
               android:layout_height="wrap_content"
               android:text="深色主题"
               android:layout_marginLeft="16dp"/>
       </RadioGroup>
       
       <! 保存按钮 >
       <Button
           android:id="@+id/btn_save_settings"
           android:layout_width="match_parent"
           android:layout_height="wrap_content"
           android:text="保存设置"
           android:layout_marginTop="16dp"/>
   
   </LinearLayout>
   </ScrollView>

关键控件说明：
 et_work_duration/et_rest_duration：自定义工作/休息时长；
 switch_sound/switch_vibrate：开关音效/震动提醒；
 rg_theme：切换应用主题；
 btn_save_settings：保存配置到SharedPreferences。

5. item_task.xml（任务列表子项布局）
   核心功能：RecyclerView的子项布局，展示单个任务信息。
   xml
   
   <?xml version="1.0" encoding="utf8"?>
   
   <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
   android:layout_width="match_parent"
   android:layout_height="wrap_content"
   android:orientation="horizontal"
   android:padding="12dp"
   android:gravity="center_vertical">
   <TextView
   
       android:id="@+id/tv_task_name"
       android:layout_width="0dp"
       android:layout_height="wrap_content"
       android:layout_weight="1"
       android:textSize="16sp"
       android:text="学习Android"/>
   
   <TextView
   
       android:id="@+id/tv_task_count"
       android:layout_width="wrap_content"
       android:layout_height="wrap_content"
       android:text="完成：3个番茄钟"
       android:textSize="14sp"
       android:layout_marginRight="16dp"/>
   
   <ImageView
   
       android:id="@+id/iv_edit"
       android:layout_width="24dp"
       android:layout_height="24dp"
       android:src="@drawable/ic_edit"/>

</LinearLayout>

关键控件说明：
 tv_task_name：展示任务名称；
 tv_task_count：展示该任务关联的番茄钟数量；
 iv_edit：点击进入任务编辑界面。
