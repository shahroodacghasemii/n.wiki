Welcome to the n wiki!
package com.chatroom.isf.myosm;

import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;

import android.Manifest;
import android.annotation.SuppressLint;
import android.content.Intent;
import android.content.pm.PackageManager;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.os.Environment;
import android.view.View;
import android.widget.EditText;
import android.widget.Toast;

import com.nbsp.materialfilepicker.MaterialFilePicker;
import com.nbsp.materialfilepicker.ui.FilePickerActivity;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.nio.channels.FileChannel;
import java.util.regex.Pattern;

public class FileActivity extends AppCompatActivity {

    EditText edt, edf, edg;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_file);

        if (Build.VERSION.SDK_INT > Build.VERSION_CODES.M && checkSelfPermission(Manifest.permission.WRITE_EXTERNAL_STORAGE) != PackageManager.PERMISSION_GRANTED) {
            requestPermissions(new String[]{Manifest.permission.WRITE_EXTERNAL_STORAGE}, 1001);
        }

        edt = findViewById(R.id.assaas);
        edf = findViewById(R.id.f);
        edg = findViewById(R.id.g);

    }

    public void packagefile(View view) {
        new MaterialFilePicker()
                // Pass a source of context. Can be:
                //    .withActivity(Activity activity)
                //    .withFragment(Fragment fragment)
                //    .withSupportFragment(androidx.fragment.app.Fragment fragment)
                .withActivity(this)
                // With cross icon on the right side of toolbar for closing picker straight away
                .withCloseMenu(true)
                // Entry point path (user will start from it)
                .withHiddenFiles(true)
                // Want to choose only jpg images
                .withTitle("Sample title")
                .withRequestCode(1000)
                .start();
    }


    public void uploadefile(View view) {
        Intent chooseFile = new Intent(Intent.ACTION_GET_CONTENT);
        chooseFile.setType("*/*");
        chooseFile = Intent.createChooser(chooseFile, "Choose a file");
        startActivityForResult(chooseFile, 1);


        File root = android.os.Environment.getExternalStorageDirectory();
        String folderName = "/nser";
        File dir = new File(root.getAbsolutePath() + folderName);
        if (!dir.exists()) {
            dir.mkdirs(); // build directory
        }

        @SuppressLint("ResourceType") InputStream in = getResources().openRawResource(R.drawable.ic_launcher_background);
        String filename = "ic_launcher_background.xml";
        File f = new File(root + folderName, filename);
        if (!f.exists()) {
            try {
                OutputStream out = new FileOutputStream(f);
                byte[] buffer = new byte[1024];
                int len;
                while ((len = in.read(buffer, 0, buffer.length)) != -1) {
                    out.write(buffer, 0, len);
                }
                in.close();
                out.close();
            } catch (FileNotFoundException e) {
                //
            } catch (IOException e) {
                //
            }
        }


    }


  /*  @Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        edg.setText(resultCode + "&&&&");
        Uri uri = data.getData();
        String src = uri.getPath();
        // src=Environment.getExternalStorageDirectory().getAbsolutePath() +"/osmdroid/aa.txt";
        File source = new File(src);
        String filename = uri.getLastPathSegment();
        // filename="aa.txt";
        File destination = new File(Environment.getExternalStorageDirectory().getAbsolutePath() + "/nser/" + filename);
        edf.setText(Environment.getExternalStorageDirectory().getAbsolutePath() + "/nser/");

        try {
            copy(source, destination);
        } catch (IOException e) {
            e.printStackTrace();
            edt.setText(e + "2");

        }
    }
*/

     @Override
     protected void onActivityResult(int requestCode, int resultCode, Intent data) {
         super.onActivityResult(requestCode, resultCode, data);

         if (requestCode == 1000 && resultCode == RESULT_OK) {
             String filePath = data.getStringExtra(FilePickerActivity.RESULT_FILE_PATH);
             String filename = "aa.txt";
             File source = new File(filePath);
             //String filename = uri.getLastPathSegment();
             // filename="aa.txt";
             File destination = new File(Environment.getExternalStorageDirectory().getAbsolutePath() + "/nser/" + filename);
             edf.setText(Environment.getExternalStorageDirectory().getAbsolutePath() + "/nser/");

             try {
                 copy(source, destination);
             } catch (IOException e) {
                 e.printStackTrace();
                 edt.setText(e + "2");

             }
             edg.setText(filePath);
             // Do anything with file
         }
     }
    private void copy(File source, File destination) throws IOException {

        FileChannel in = new FileInputStream(source).getChannel();
        FileChannel out = new FileOutputStream(destination).getChannel();

        try {
            in.transferTo(0, in.size(), out);
        } catch (Exception e) {
            e.printStackTrace();
            edt.setText(edt.getText() + "1");
            // post to log
        } finally {
            if (in != null)
                in.close();
            if (out != null)
                out.close();
        }
    }

    private void fiiil(View view) {


    }

    @Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        switch (requestCode) {
            case 1001:
                if (grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                    Toast.makeText(FileActivity.this, "yes",
                            Toast.LENGTH_SHORT).show();
                } else {
                    Toast.makeText(FileActivity.this, "no",
                            Toast.LENGTH_SHORT).show();
                }
        }
    }
}
