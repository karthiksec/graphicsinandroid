
# Ex. No.: 07 -  Design an application that draws basic graphical primitives on the screen.

---

## AIM:

To create and design an Android application that draws basic graphical primitives on the screen using Android Studio.

---

## EQUIPMENT REQUIRED:

Android Studio(Latest Version)

---

## ALGORITHM:

Step 1: Open Android Studio, then click File -> New -> New Project.

Step 2: Then type the Application name as “graphical″ and click Next. 

Step 3: Select the Minimum SDK as shown below, then click Next.

Step 4: Then select the Empty Activity and click Next. Finally, click Finish.

Step 5: Design the layout in activity_main.xml.

Step 6: Draw basic object details given in the MainActivity file.

Step 7: Save and run the application.

---

## PROGRAM:

```
Program to create and design an Android application that draws basic graphical primitives on the screen.
Developed by: KARTHIK G
Registration Number: 212223220043
```


## MAINACTIVITY.JAVA


```
package com.example.graphicsinandroid;

import android.app.Activity;
import android.graphics.Bitmap;
import android.graphics.Canvas;
import android.graphics.Color;
import android.graphics.Paint;
import android.os.Bundle;
import android.widget.ImageView;

public class MainActivity extends Activity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Create Bitmap
        Bitmap bg = Bitmap.createBitmap(
                720,
                1280,
                Bitmap.Config.ARGB_8888
        );

        // Find ImageView
        ImageView imageView = findViewById(R.id.imageView1);

        // Display Bitmap
        imageView.setImageBitmap(bg);

        // Create Canvas
        Canvas canvas = new Canvas(bg);

        // Background color
        canvas.drawColor(Color.rgb(245, 247, 250));

        // Paint object
        Paint paint = new Paint(Paint.ANTI_ALIAS_FLAG);

        // -------------------------------
        // TITLE
        // -------------------------------

        paint.setColor(Color.rgb(40, 50, 70));
        paint.setTextSize(55);
        paint.setTextAlign(Paint.Align.CENTER);
        paint.setTypeface(android.graphics.Typeface.DEFAULT_BOLD);

        canvas.drawText("ANDROID GRAPHICS", 360, 90, paint);

        // -------------------------------
        // CIRCLE
        // -------------------------------

        paint.setTextSize(40);
        paint.setColor(Color.rgb(30, 100, 220));
        paint.setTextAlign(Paint.Align.CENTER);

        canvas.drawText("Circle", 180, 180, paint);

        paint.setColor(Color.rgb(70, 140, 240));
        canvas.drawCircle(180, 330, 120, paint);

        // -------------------------------
        // RECTANGLE
        // -------------------------------

        paint.setColor(Color.rgb(230, 120, 40));
        paint.setTextSize(40);

        canvas.drawText("Rectangle", 540, 180, paint);

        paint.setColor(Color.rgb(245, 155, 70));
        canvas.drawRect(430, 220, 650, 500, paint);

        // -------------------------------
        // SQUARE
        // -------------------------------

        paint.setColor(Color.rgb(40, 160, 90));
        paint.setTextSize(40);

        canvas.drawText("Square", 180, 610, paint);

        paint.setColor(Color.rgb(80, 190, 120));
        canvas.drawRect(60, 650, 300, 890, paint);

        // -------------------------------
        // LINE
        // -------------------------------

        paint.setColor(Color.rgb(150, 70, 190));
        paint.setTextSize(40);

        canvas.drawText("Line", 540, 610, paint);

        paint.setColor(Color.rgb(150, 70, 190));
        paint.setStrokeWidth(12);

        canvas.drawLine(540, 670, 540, 890, paint);

        // Reset text alignment
        paint.setTextAlign(Paint.Align.LEFT);
    }
}

```


## ACTIVITY_MAIN.XML


```

<?xml version="1.0" encoding="utf-8"?>

<FrameLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <ImageView
        android:id="@+id/imageView1"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:scaleType="fitXY" />

</FrameLayout>

```

## ANDROID_MANIFEST.XML


```

<?xml version="1.0" encoding="utf-8"?>

<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <application
        android:allowBackup="true"
        android:label="GraphicsInAndroid"
        android:supportsRtl="true"
        android:theme="@android:style/Theme.Material.Light.NoActionBar">

        <activity
            android:name=".MainActivity"
            android:exported="true">

            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

        </activity>

    </application>

</manifest>

```


---

## OUTPUT


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8d2f726e-3ecd-45fa-8afb-21ee8ef0a599" />

---

## RESULT

Thus, a Simple Android Application to create and design an Android application that draws basic graphical primitives on the screen using Android Studio is developed and executed successfully.
