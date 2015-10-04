Welcome to the Note_devil wiki!

1:切换标签页

TabHost tab = ((TabActivity)getParent()).getTabHost();

tab.setCurrentTab(目标标签页);

主要就是获取到当前Activity的父级Tabhost，然后调用其方法实现转换

2：tab间传送数据

采用的安卓的SharedPreferences

存入数据：

SharedPreferences settings = getSharedPreferences("setting", 0);

SharedPreferences.Editor editor = settings.edit();

editor.putString("title", title);

editor.putString("content", content);

editor.putString("n_id", n_id);

editor.commit();

获取数据：

SharedPreferences settings = getSharedPreferences("setting", 0);

        if(settings != null){

            String title = settings.getString("title", "");

            String content = settings.getString("content", "");

            int id = Integer.parseInt(settings.getString("n_id", ""));

        }

3:长按菜单实现

ItemOnLongClick（）

onContextItemSelected（）