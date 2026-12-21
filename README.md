
package com.example.sumanquiz

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            SumanQuizApp()
        }
    }
}

@Composable
fun SumanQuizApp() {
    var selectedClass by remember { mutableStateOf("") }

    val classes = listOf(
        "Class 9",
        "Class 10",
        "Class 11",
        "Class 12"
    )

    MaterialTheme {
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(20.dp),
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Spacer(modifier = Modifier.height(35.dp))

            Text(
                text = "SUMAN QUIZ",
                fontSize = 32.sp
            )

            Text(
                text = "Learn • Practice • Succeed",
                fontSize = 16.sp
            )

            Spacer(modifier = Modifier.height(35.dp))

            Text(
                text = "अपनी कक्षा चुनें",
                fontSize = 23.sp
            )

            Spacer(modifier = Modifier.height(20.dp))

            classes.forEach { item ->
                Button(
                    onClick = {
                        selectedClass = item
                    },
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(6.dp)
                ) {
                    Text(item)
                }
            }

            if (selectedClass.isNotEmpty()) {
                Text(
                    text = "$selectedClass चुना गया!",
                    fontSize = 20.sp
                )
            }
        }
    }
}
