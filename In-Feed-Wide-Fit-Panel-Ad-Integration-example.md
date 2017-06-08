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