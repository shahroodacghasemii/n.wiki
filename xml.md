<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".FileActivity">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical">

        <Button
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:onClick="uploadefile"
            android:text="upload"></Button>

        <EditText
            android:layout_margin="10dp"
            android:id="@+id/assaas"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="saaaa"></EditText>


        <EditText
            android:layout_margin="10dp"
            android:id="@+id/f"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="saaaa"></EditText>


        <EditText
            android:layout_margin="10dp"
            android:id="@+id/g"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="saaaa"></EditText>
    </LinearLayout>


</RelativeLayout>