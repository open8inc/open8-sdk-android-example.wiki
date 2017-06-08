# Preparation
1. Initialize the SDK when the app is launched. This need to be done once only in the entire app life cycle.

    ```java
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        O8Agent.getInstance().init(getApplicationContext(), "your app id");
        setContentView(R.layout.main_demo_page);

        //...
    }
    ```

2. On the activity/fragment where the feeds are displayed, instantiate an InFeedAdManager and AdActivityLifeCycleBroadcaster. Register the ad manager as a listener.

    ```java
    AdActivityLifeCycleBroadcaster broadcaster;

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        broadcaster = new AdActivityLifeCycleBroadcaster();
        InFeedAdManager adManager = new InFeedAdManager();
        broadcaster.registerListener(adManager);
        //...
    }
    ````
3. Remember to broadcast the pause and resume events.
    ```java
    @Override
    public void onPause() {
        super.onPause();
        broadcaster.onActivityPaused();
    }

    @Override
    public void onResume() {
        super.onResume();
        broadcaster.onActivityResumed();
    }
    ```

# RecyclerView Adapter
1. For each ad item, create a new InFeedAdPresenter.    
    ```java
    private HashMap<Integer, InFeedAdPresenter> positionToPresenterMap;
    //For logging purpose only. True if the items in the recycler view are removable.
    private Boolean cellRemovable = false;
    //Enable developer to choose what type of ad to be displayed.
    private String area = "area";

    InFeedAdAdapter(int nrOfArticles, int[] adPosition, InFeedAdManager adManager, AdActivityLifeCycleBroadcaster broadcaster) {
        //...
        for (int pos: adPosition) {
            InFeedAdPresenter presenter = adManager.newPresenter(cellRemovable, area);
            //positionToPresenterMap.put(adManager.newPresenter(cellRemovable)) if you don't wish to specify an area
            positionToPresenterMap.put(pos, presenter);   
            presenter.requestAd();
        }
    }
    ```