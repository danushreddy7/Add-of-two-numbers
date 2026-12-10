# Add-of-two-numbers

<h3>T Danush Reddy</h3>
<h3>212223040029</h3>
<h3>DATE: 10/12/2026</h3>


## AIM:
To develop an Android application using Java in Android Studio to get two numbers from the user, calculate their sum, and display the addition result in a TextView

## PROCEDURE
1. Open Android Studio and create a new project.
2. Select Empty Views Activity and choose Java as the programming language.
3. Design the user interface using XML layout.
4. Add two EditText fields to get two numbers from the user.
5. Add a Button to perform the addition operation.
6. Add a TextView to display the result.
7. Initialize the EditText, Button, and TextView using findViewById().
8. Use setOnClickListener() to perform the addition when the button is clicked.
9. Convert the entered values into numbers and calculate their sum.
10. Display the summation value in the TextView.
11. Run the application on an emulator or Android device and verify the output
## PROGRAM:
MainActivity.java
```
package com.example.addtionoftwonumbers;

import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    private EditText num1, num2;
    private TextView result;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        num1 = findViewById(R.id.num1);
        num2 = findViewById(R.id.num2);
        Button add = findViewById(R.id.add);
        result = findViewById(R.id.result);

        add.setOnClickListener(v -> {
            String a = num1.getText().toString().trim();
            String b = num2.getText().toString().trim();

            if (!a.isEmpty() && !b.isEmpty()) {
                try {
                    double n1 = Double.parseDouble(a);
                    double n2 = Double.parseDouble(b);

                    double sum = n1 + n2;
                    String formattedSum = (sum == (long) sum)
                            ? String.valueOf((long) sum)
                            : String.valueOf(sum);
                    result.setText(getString(R.string.sum_result, formattedSum));
                } catch (NumberFormatException e) {
                    result.setText(getString(R.string.invalid_input));
                }
            } else {
                result.setText(getString(R.string.enter_both_numbers));
            }
        });
    }
}
```
activity_main.xml
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical"
    android:padding="20dp">

    <EditText
        android:id="@+id/num1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:autofillHints="none"
        android:hint="@string/hint_first_number"
        android:inputType="numberDecimal|numberSigned"
        android:minHeight="48dp" />

    <EditText
        android:id="@+id/num2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:autofillHints="none"
        android:hint="@string/hint_second_number"
        android:inputType="numberDecimal|numberSigned"
        android:minHeight="48dp" />

    <Button
        android:id="@+id/add"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/btn_add" />

    <TextView
        android:id="@+id/result"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:gravity="center"
        android:text="@string/result_placeholder"
        android:textSize="22sp" />

</LinearLayout>
```
## OUTPUT:
<img width="380" height="972" alt="image" src="https://github.com/user-attachments/assets/1a48f226-8ac1-497c-8a34-286f727acc1d" />


## RESULT:
Thus, the Android application for addition of two numbers was successfully developed and executed using Java in Android Studio.
