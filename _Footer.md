<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="-1"
    android:layout_height="-1">

    <android.support.design.widget.CoordinatorLayout
        android:id="@ref/0x7f1100e2"
        android:background="@ref/0x0106000d"
        android:layout_width="-1"
        android:layout_height="-1">

        <LinearLayout
            android:orientation="1"
            android:visibility="0"
            android:layout_width="-1"
            android:layout_height="-1">

            <include
                layout="@layout/toolbar" />

            <ProgressBar
                android:id="@ref/0x7f1100e3"
                android:visibility="2"
                android:layout_width="-1"
                android:layout_height="@ref/0x7f0b0147"
                android:indeterminate="false"
                android:progressDrawable="@ref/0x7f020267"
                style="?android:attr/progressBarStyleHorizontal" />

            <android.support.v4.widget.SwipeRefreshLayout
                android:id="@ref/0x7f1100e4"
                android:background="@ref/0x0106000d"
                android:layout_width="-1"
                android:layout_height="-1">

                <WebView
                    android:id="@ref/0x7f1100e5"
                    android:scrollbars="0x0"
                    android:layout_width="dimension(257)"
                    android:layout_height="dimension(257)" />
            </android.support.v4.widget.SwipeRefreshLayout>
        </LinearLayout>
    </android.support.design.widget.CoordinatorLayout>

    <ProgressBar
        android:id="@ref/0x7f1100e6"
        android:layout_width="dimension(12801)"
        android:layout_height="dimension(12801)"
        android:indeterminate="true"
        android:layout_centerInParent="true" />
</RelativeLayout>
