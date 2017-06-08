# Getting Started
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
4. 