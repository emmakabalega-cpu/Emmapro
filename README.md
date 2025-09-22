<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp"
    android:gravity="center">

    <TextView
        android:id="@+id/result_text"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:textSize="32sp"
        android:gravity="end"
        android:background="@android:color/darker_gray"
        android:padding="16dp"
        android:layout_marginBottom="16dp" />

    <GridLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:columnCount="4"
        android:rowCount="5"
        android:alignmentMode="alignMargins"
        android:useDefaultMargins="true">

        <!-- Row 1 -->
        <Button android:id="@+id/btn7" android:text="7" />
        <Button android:id="@+id/btn8" android:text="8" />
        <Button android:id="@+id/btn9" android:text="9" />
        <Button android:id="@+id/btnDivide" android:text="/" />

        <!-- Row 2 -->
        <Button android:id="@+id/btn4" android:text="4" />
        <Button android:id="@+id/btn5" android:text="5" />
        <Button android:id="@+id/btn6" android:text="6" />
        <Button android:id="@+id/btnMultiply" android:text="*" />

        <!-- Row 3 -->
        <Button android:id="@+id/btn1" android:text="1" />
        <Button android:id="@+id/btn2" android:text="2" />
        <Button android:id="@+id/btn3" android:text="3" />
        <Button android:id="@+id/btnMinus" android:text="-" />

        <!-- Row 4 -->
        <Button android:id="@+id/btn0" android:text="0" />
        <Button android:id="@+id/btnDot" android:text="." />
        <Button android:id="@+id/btnEquals" android:text="=" />
        <Button android:id="@+id/btnPlus" android:text="+" />

        <!-- Row 5 -->
        <Button android:id="@+id/btnClear" android:text="C"
            android:layout_columnSpan="4" android:layout_width="match_parent" />
    </GridLayout>
</LinearLayout>
