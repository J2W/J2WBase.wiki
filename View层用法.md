### View层
说明: 通过接口跟Presenter层交互，所以方法都以接口定义 然后具体actvity实现

####暂时提供以下接口和实现类
接口:<br />
1.J2WActivityIView 普通<br />
2.J2WActionBarIView 自定义标题栏<br />
3.J2WFragmentIView 普通fragment<br />
4.J2WListFragmentIView 列表fragment <br />
实现类:<br />
1.J2WBaseActivity 普通<br />
2.J2WBaseActoinBarActivity 自定义标题栏<br />
3.J2WBaseFragment 普通fragment<br />
4.J2WBaseListFragment 列表fragment<br />

### Presenter层
####暂时提供以下接口和实现类
接口:<br />
1.J2WIPresenter<br />
实现类:<br />
1.J2WPresenter<br />
帮助类:<br />
1.J2WHelper modules模块接口<br />

####提供@Background 注解 子线程执行方法
参数提供:<br />
1.SINGLE 串行执行<br />
2.MULTI  并行执行<br />
参考代码:<br />
1.默认为MULTI<br />

    @Background
    @Override public void setValues() {
    
    }
         
2.设置串行<br />

    @Background(SINGLE)
    @Override public void setValues() {
    
    }
    
3.J2WPresenter 提供方法内部错误后捕捉异常方法<br />
说明: 实现该方法处理自己的异常处理  <br />

    /**
     * 方法错误处理
     * s 参数  方法名称
     * throwable 参数  异常接口
     */
    public void methodError(String s, Throwable throwable) {
        L.e(throwable.toString());
    }
    
####提供@Presenter 注解 给View层注入业务类
说明：<br />
1.TestListFragmentPresenter 是 TestListIPresenter 的 实现类<br />
    
    @Presenter(TestListFragmentPresenter.class)
    public class TestListFragment extends J2WBaseListFragment<TestListIPresenter>{
    }
    
### 使用说明:
简介: 简单用 展示一个列表为例子 , 以后继续完善 <br />
1.定义View 层接口<br />

    public interface TestListIView extends J2WListFragmentIView {
       //显示列表  void setData(java.util.List list) 默认父类方法 
       //可以加其他方法, 这里暂时什么都不写！
    }
2.定义Presneter 层 接口<br />

    public interface TestListIPresenter extends J2WIPresenter {
        public void setValues(); //加载数据后 显示列表
    }
3.创建Presneter 业务处理类<br />
说明：继承 J2WPresenter<TestListIView>  第一个泛型 是 View层接口<br />

    public class TestListFragmentPresenter extends J2WPresenter<TestListIView> implements TestListIPresenter //业务逻辑层接口 { 
    	@Override public String initTag() {
    		return "TestListFragmentPresenter";
    	}
    
        //当前类方法出现异常的时候调用该方法
        @Override
        public void methodError(String s, Throwable throwable) {
            L.i(s+":"+throwable.toString());
        }

    
        @Background   //注解为在子线程执行方法
    	@Override public void setValues() {
    	    List<String> list = new ArrayList<String>();
    		list.add("a");
    		list.add("a");
    		list.add("a");
    		list.add("a");
    		list.add("a");
    		list.add("a");
    		list.add("a");
    		
    		try {
                Thread.sleep(3000); //延迟3秒后显示
            } catch (InterruptedException e) {
            	e.printStackTrace();
            }
    		
    		getView().setData(list);//调用View层接口
    	}
    }
4.创建AdapterItem<br />

    public class TestItemAdapter extends J2WBaseAdapterItem<String> {
    	@InjectView(R.id.text) View test;
    
    	@Override public int getItemLayout() {
    		return R.layout.item_test;
    	}
    
    	@Override public void init(View view) {
    		ButterKnife.inject(this,view);
    	}
    
        @OnClick(R.id.text)
        public void onClickTest(){
            Toast.makeText(J2WHelper.getInstance().getApplicationContext(), "点击了", Toast.LENGTH_SHORT).show();
    
        }
        
    	@Override public void bindData(String s) {
    		((TextView) test).setText(s);
    	}
    }

5.创建View 显示类<br />

    @Presenter(TestListFragmentPresenter.class) //注入业务类
    public class TestListFragment extends J2WBaseListFragment<TestListIPresenter> implements TestListIView //View层接口 {
    
    	@Override public String initTag() {iew
    		return "TestListFragment";
    	}
    
    	@Override public J2WBaseAdapterItem getJ2WAdapterItem() {
    		return new TestItemAdapter(); // 第4步 的类
    	}
    
    	@Override public void initData(Bundle savedInstanceState) {
    		super.initData(savedInstanceState);
    		getPresenter().setValues(); //调用业务逻辑类
    	}
    	
    }
    
说明: 
1.View层 里 直接调用 getPresenter() 就能拿到业务逻辑类 引用！<br />
2.Presenter层 里 直接调用 getView() 就能拿到显示类 引用！<br />

注意: 销毁引用处理内部已经完成！如果当前视图被销毁，View层方法不会被回掉，不用担心空指针或其他情况！

### Viewpager
说明: 继承 J2WBaseViewPagerAcitvity<br />
####配合J2WBaseFragment 使用

        //J2WBaseFragment 提供延迟初始化, 当Viewpager滑动到当前页面，初始化一次，以后不在调用
        @Override
        public void initDelayedData() {
            super.initDelayedData();
        }
        //当Viewpager滑动到当前页面，每次都需要刷新的话 重写onResume
        @Override
        public void onResume() {
            super.onResume();

        }
        //当Viewpager离开当前页面 会执行 onPause(); 做处理
        @Override
        public void onPause() {
            super.onPause();

        }

####提供修改TabsItem接口

        public int getTabsBackgroundResource(); // 背景颜色

        public boolean getTabsShouldExpand();// 设置Tab是自动填充满屏幕的

        public int getTabsDividerColor();// 设置Tab的分割线是透明的

        public int getTabsTitleColor(); // 设置Tab的文字颜色

        public int getTabsTitleSize();// 设置Tab标题文字的大小

        public int getTabsSelectedTitleColor();// 设置选中Tab文字的颜色

        public int getTabsIndicatorColor();// 设置Tab Indicator 指示灯的颜色

        public int getTabsOnClickTitleColor();//设置点击颜色

        public int getTabsUnderlineColor();//设置Tab底部线的颜色

        public int getTabsUnderlineHeight();//设置Tab底部线的高度

    
####提供4种适配器类型
1.DefaultPagerAdapter  - 文本<br />

        @Override public ViewPagerModel[] getViewPagerModels() {
            	ViewPagerModel viewPagerModel = new ViewPagerModel();
            	viewPagerModel.title = "我的主页";
            	viewPagerModel.fragment = new Fragment1();
            
            	ViewPagerModel viewPagerModel1 = new ViewPagerModel();
            	viewPagerModel1.title = "我的病人";
            	viewPagerModel1.fragment = new Fragment2();
            
            	ViewPagerModel viewPagerModel2 = new ViewPagerModel();
            	viewPagerModel2.title = "我的工作";
            	viewPagerModel2.fragment = new Fragment3();
            
            	ViewPagerModel viewPagerModel3 = new ViewPagerModel();
            	viewPagerModel3.title = "我的工作";
            	viewPagerModel3.fragment = new Fragment4();
            	return new ViewPagerModel[] { viewPagerModel, viewPagerModel1, viewPagerModel2, viewPagerModel3 };
        }
        
        //适配器类型
        @Override public PagerAdapter getPagerAdapter() {
           		return new DefaultPagerAdapter();
        }
        
2.DefaultIconPagerAdapter - 图标<br />
    
    	@Override public ViewPagerModel[] getViewPagerModels() {
    		ViewPagerModel viewPagerModel = new ViewPagerModel();
            viewPagerModel.icon = R.drawable.tab_infusion;
    		viewPagerModel.fragment = new Fragment1();
    
    		ViewPagerModel viewPagerModel1 = new ViewPagerModel();
            viewPagerModel1.icon = R.drawable.tab_mypatient;
    
            viewPagerModel1.fragment = new Fragment2();
    
    		ViewPagerModel viewPagerModel2 = new ViewPagerModel();
            viewPagerModel2.icon = R.drawable.tab_mywork;
    
            viewPagerModel2.fragment = new Fragment3();
    
    		ViewPagerModel viewPagerModel3 = new ViewPagerModel();
            viewPagerModel3.icon = R.drawable.tab_personal;
    
            viewPagerModel3.fragment = new Fragment4();
    		return new ViewPagerModel[] { viewPagerModel, viewPagerModel1, viewPagerModel2, viewPagerModel3 };
    	}
    
    	@Override public String initTag() {
    		return "TestViewPagerActivity";
    	}
    
    	@Override public PagerAdapter getPagerAdapter() {
    		return new DefaultIconPagerAdapter();
    	}
    	
3.DefaultCountPagerAdapter - 文本 + 数量<br />

    	@Override public ViewPagerModel[] getViewPagerModels() {
    		ViewPagerModel viewPagerModel = new ViewPagerModel();
    		viewPagerModel.title = "我的主页";
    		viewPagerModel.fragment = new Fragment1();
    
    		ViewPagerModel viewPagerModel1 = new ViewPagerModel();
    		viewPagerModel1.title = "我的病人";
    		viewPagerModel1.fragment = new Fragment2();
    
    		ViewPagerModel viewPagerModel2 = new ViewPagerModel();
    		viewPagerModel2.title = "我的工作";
    		viewPagerModel2.fragment = new Fragment3();
    
    		ViewPagerModel viewPagerModel3 = new ViewPagerModel();
    		viewPagerModel3.title = "我的工作";
    		viewPagerModel3.fragment = new Fragment4();
    		return new ViewPagerModel[] { viewPagerModel, viewPagerModel1, viewPagerModel2, viewPagerModel3 };
    	}
    
    	@Override public PagerAdapter getPagerAdapter() {
    		return new DefaultCountPagerAdapter();
    	}
    
        @Override
        public void initData(Bundle savedInstanceState) {
            super.initData(savedInstanceState);
            setTitleCount(0,"20");
            setTitleCount(1,"30");
            setTitleCount(2,"40");
            setTitleCount(3,"50");
        }
        
4.CustomPagerAdapter - 自定义<br />

    	int	icon[]	= { R.drawable.tab_infusion, R.drawable.tab_mypatient, R.drawable.tab_mywork, R.drawable.tab_personal };
    
        String value[] = {"我的主页","我的工作","我的工1","我的工2"};
    
    	@Override public int getViewPagerItemLayout() {
    		return R.layout.tab_content;
    	}
    
    	@Override public ViewPagerModel[] getViewPagerModels() {
    		ViewPagerModel viewPagerModel = new ViewPagerModel();
    		viewPagerModel.title = "我的主页";
    		viewPagerModel.fragment = new Fragment1();
    
    		ViewPagerModel viewPagerModel1 = new ViewPagerModel();
    		viewPagerModel1.title = "我的病人";
    		viewPagerModel1.fragment = new Fragment2();
    
    		ViewPagerModel viewPagerModel2 = new ViewPagerModel();
    		viewPagerModel2.title = "我的工作";
    		viewPagerModel2.fragment = new Fragment3();
    
    		ViewPagerModel viewPagerModel3 = new ViewPagerModel();
    		viewPagerModel3.title = "我的工作";
    		viewPagerModel3.fragment = new Fragment4();
    		return new ViewPagerModel[] { viewPagerModel, viewPagerModel1, viewPagerModel2, viewPagerModel3 };
    	}
    
    	@Override public String initTag() {
    		return "TestViewPagerActivity";
    	}
    
    	@Override public PagerAdapter getPagerAdapter() {
    		return new CustomPagerAdapter();
    	}
    
    	@Override public void initTab(View view, int position) {
    		ImageView mImageView = (ImageView) view.findViewById(R.id.tab_imageview);
    		TextView mTextView = (TextView) view.findViewById(R.id.tab_textview);
    		mImageView.setBackgroundResource(icon[position]);
    		mTextView.setText(value[position]);
    	}

#### style - 可以修改tab高度 默认48dp

    <style name="J2W.Layout.ViewPagerTabStrip">
        <item name="android:layout_height">100dp</item>
    </style>

### TabHost
说明: <br />
1.继承 J2WBaseTabHostAcitvity<br />
2.内容fragment和TabsItem修改接口，与viewpager一致<br />
参考代码：

    int	icon[]	= { R.drawable.tab_infusion, R.drawable.tab_mypatient, R.drawable.tab_mywork, R.drawable.tab_personal };

    String value[] = {"我的主页","我的工作","我的工1","我的工2"};

    @Override public String initTag() {
        return "TestViewPagerActivity";
    }

    @Override
    public int getTabsContentLayout() {
        return R.layout.tab_content;
    }

    @Override public void initTab(View view, int position) {
        ImageView mImageView = (ImageView) view.findViewById(R.id.tab_imageview);
        TextView mTextView = (TextView) view.findViewById(R.id.tab_textview);
        mImageView.setBackgroundResource(icon[position]);
        mTextView.setText(value[position]);
    }

    @Override public ViewPagerModel[] getViewPagerModels() {
        ViewPagerModel viewPagerModel = new ViewPagerModel();
        viewPagerModel.title = "我的主页";
        viewPagerModel.fragment = new Fragment1();

        ViewPagerModel viewPagerModel1 = new ViewPagerModel();
        viewPagerModel1.title = "我的病人";
        viewPagerModel1.fragment = new Fragment2();

        ViewPagerModel viewPagerModel2 = new ViewPagerModel();
        viewPagerModel2.title = "我的工作";
        viewPagerModel2.fragment = new Fragment3();

        ViewPagerModel viewPagerModel3 = new ViewPagerModel();
        viewPagerModel3.title = "我的工作";
        viewPagerModel3.fragment = new Fragment4();
        return new ViewPagerModel[] { viewPagerModel, viewPagerModel1, viewPagerModel2, viewPagerModel3 };
    }

    //选中状态设置
    private View oldView;
    private int oldPosition;
    @Override
    public void onExtraPageSelected(View view,int position) {
        super.onExtraPageSelected(view,position);
        if(oldView != null){
            ImageView mImageView = (ImageView) oldView.findViewById(R.id.tab_imageview);
            mImageView.setBackgroundResource(icon[oldPosition]);
        }

        ImageView mImageView = (ImageView) view.findViewById(R.id.tab_imageview);
        mImageView.setBackgroundResource(R.drawable.ic_launcher);

        oldView = view;
        oldPosition = position;
    }
#### style - 可以修改tab高度 默认48dp

    <style name="J2W.Layout.TabHost">
        <item name="android:layout_height">100dp</item>
    </style>