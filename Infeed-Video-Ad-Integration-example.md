# Summary
1. Initialize the SDK.

2. Request ad in background using AdPresenter.

3. Create a view holder for infeed ad view.

4. Display the requested ad on binding.

# Initialization
1. Initialize the SDK when the app is launched. This need to be done once only in the entire app life cycle.

    ```java
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        O8Agent.getInstance().init(getApplicationContext(), "your app key here");
        setContentView(R.layout.main_demo_page);

        //...
    }
    ```
2. (Optional) Non-default behaviour can be achieved by initializing O8Agent with an O8Config object. For more information on configurable behaviour, please refer to [Optional Configuration](#optional-configuration).

    ```java
    O8Config config = new O8Config.Builder().build();
    O8Agent.getInstance().init(getApplicationContext(), "your app key here", config);
    ```


3. On the activity/fragment where the feeds are displayed, instantiate an InFeedAdManager and AdActivityLifeCycleBroadcaster. Register the ad manager as a listener.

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
4. Remember to broadcast the pause and resume events.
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
1. For each ad item, create a new InFeedAdPresenter. presenter.requestAd() will start requesting ad from the ad server in the background.
    ```java
    private HashMap<Integer, InFeedAdPresenter> positionToPresenterMap;
    //For logging purpose only. True if the items in the recycler view are removable.
    private Boolean cellRemovable = false;

    InFeedAdAdapter(int nrOfArticles, int[] adPosition, InFeedAdManager adManager, AdActivityLifeCycleBroadcaster broadcaster) {
        //...
        for (int pos: adPosition) {
            InFeedAdPresenter presenter = adManager.newPresenter(cellRemovable);
            //If you are given an area from OPEN8.
            //InFeedAdPresenter presenter = adManager.newPresenter(cellRemovable, "area name");
            positionToPresenterMap.put(pos, presenter);   
            presenter.requestAd();
        }
    }
    ```

2. Create the InFeedAdView holder and register the view as a listener to the life cycle broadcaster.
    ```java
    @Override
    public RecyclerView.ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        //...
        InFeedWideFitPanelView inFeedWideFitPanelView = new InFeedWideFitPanelView(parent.getContext(), null);
        AdViewHolder vh = new AdViewHolder(inFeedWideFitPanelView);
        broadcaster.registerListener(inFeedWideFitPanelView);
        //... 
    }

    private static class AdViewHolder extends RecyclerView.ViewHolder {
        InFeedWideFitPanelView adView;
        AdViewHolder(InFeedWideFitPanelView v) {
            super(v);
            adView = v;
        }
    }
    ```
3. (Optional) If you wish to customize your view, uncomment the following codes:
    ```java
    float fontSize = parent.getContext().getResources().getDimension(R.dimen.custom_size);
    inFeedWideFitPanelView.customizeDescription(new O8Font(Typeface.SANS_SERIF, Color.BLUE, fontSize));
    inFeedWideFitPanelView.customizeLandingPageButton(new O8Font(Typeface.SANS_SERIF, Color.RED, fontSize));
    inFeedWideFitPanelView.customizeTitle(new O8Font(Typeface.SANS_SERIF, Color.GREEN, fontSize))
    ```
4. Set the view as a listener for InFeedAdPresenter on binding. If ad is already available, it will be rendered immediately. Otherwise the view will be hidden until the ad is available.
    ```java
    @Override
    public void onBindViewHolder(RecyclerView.ViewHolder holder, int position) {
        //...
        AdViewHolder adViewHolder = (AdViewHolder) holder;
        positionToPresenterMap.get(position).setOnAdAvailableListener(adViewHolder.adView);
        //...
    }
    ```
# Optional Configuration
* Data Saving Mode
  
  By default, ad request will always be initiated regardless of whether the user is on WiFi or on mobile 
  network. If data saving mode is enabled, then the ad will only be requested if the user is on WiFi.
  ```java
  O8Config config = new O8Config.Builder().enableDataSavingMode().build();
  ```

* Chrome Custom Tab

  By default, external browser will be launched whenever a user click on a link on the ad. If Chrome Custom Tab 
  is enabled, the link will be launched in Chrome Custom Tab instead.
  ```java
  O8Config config = new O8Config.Builder().enableChromeCustomTab().build();
  ```

# Known Limitations
1. As of the current version of the SDK, ad view recycling is not supported. Turn off recycling for ad view as follows:
    ```java
    recylclerView.getRecycledViewPool().setMaxRecycledViews(AD_VIEW_TYPE, 0);
    ```
2. An instance of MediaPlayer is created for each Ad, which will increase the memory consumption as more ads are added. Each ad will also resulted in more data consumption due to video preparation.