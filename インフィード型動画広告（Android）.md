# SDKを初期化
1. アプリ起動時に、一度だけSDKを初期化して下さい。 ＜your app key＞には株式会社オープンエイトより発行されたAPP KEYを設定します。
    ```java
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        O8Agent.getInstance().init(getApplicationContext(), "your app key");
        setContentView(R.layout.main_demo_page);

        //...
    }
    ```

2. 広告を入れるアクティビティ/フラグメントで、 InFeedAdManagerとAdActivityLifeCycleBroadcasterのインスタンスを生成し、リスナーとしてadManagerに登録して下さい。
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
3. onPause()とonResume()に以下のコードを追加します。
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
1. 広告ごとに、以下のように新しいInFeedAdPresenterインスタンスを生成します。 presenter.requestAd()が呼び出された後、バックグランドで広告の取得が開始されます。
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
            //adManager.newPresenter(cellRemovable) if you don't wish to specify an area
            positionToPresenterMap.put(pos, presenter);   
            presenter.requestAd();
        }
    }
    ```

2. インフィード広告のビューを作成します。リスナーとしてビューを登録して下さい。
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
3. ビューをカスタマイズする場合は、次のコードのコメントを外してください。
    ```java
    float fontSize = parent.getContext().getResources().getDimension(R.dimen.custom_size);
    inFeedWideFitPanelView.customizeDescription(new O8Font(Typeface.SANS_SERIF, Color.BLUE, fontSize));
    inFeedWideFitPanelView.customizeLandingPageButton(new O8Font(Typeface.SANS_SERIF, Color.RED, fontSize));
    inFeedWideFitPanelView.customizeTitle(new O8Font(Typeface.SANS_SERIF, Color.GREEN, fontSize))
    ```
4. onBindViewHolderでsetOnAdAvailableListenerの設定を行います。広告の取得が完了すると、setOnAdAvailableListenerが呼び出され広告が表示されます。広告が取得できない場合は、広告が取得されるまでビューは非表示となります。
    ```java
    @Override
    public void onBindViewHolder(RecyclerView.ViewHolder holder, int position) {
        //...
        AdViewHolder adViewHolder = (AdViewHolder) holder;
        positionToPresenterMap.get(position).setOnAdAvailableListener(adViewHolder.adView);
        //...
    }
    ```
# リサイクルの設定
1. 現在のバージョンでは、インフィード広告ビューのリサイクルはサポートされていません。広告ビューのリサイクルを次のように無効にして下さい。:
    ```java
    recylclerView.getRecycledViewPool().setMaxRecycledViews(AD_VIEW_TYPE, 0);
    ```
# 注意事項
1. 広告ごとにMediaPlayerのインスタンスが作成されます。広告が増えるにつれメモリ消費量が増加しますので１画面に複数の広告を表示される場合はご注意下さい。