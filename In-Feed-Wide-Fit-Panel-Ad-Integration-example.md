# Getting Started
1. Initialize the SDK when the app is launched. This need to be done once only in the entire app life cycle.

`    @Override`
    `public void onCreate(Bundle savedInstanceState) {`
        `super.onCreate(savedInstanceState);`
        `O8Agent.getInstance().init(getApplicationContext(), "your app key");`
        `setContentView(R.layout.main_demo_page);`
        `//...`
    `}`