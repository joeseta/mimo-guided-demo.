MIMO DEMO — SEPARATE PUBLIC WEBSITE
===================================
Contains fictional numbers only; no Supabase, bank access, secrets, or Dominic's live MIMO app code.

TO PUBLISH
1. GitHub: Create a NEW repository named mimo-guided-demo. Set PUBLIC because only fictional demo files are included.
2. In GitHub use Add file > Upload files. Unzip this package first. Upload render.yaml and the three HTML files within the public/ folder, preserving the 'public' folder.
   Alternative: upload all 3 HTML files at repository root, then use Publish Directory '.' and no render.yaml.
3. Render dashboard: New > Static Site; select the new GitHub repository.
4. Publish Directory: public. Build Command: echo ready (or leave default if Render permits).
5. Deploy; once live, copy the URL shown by Render (do not guess it).
6. iPhone Safari: open live URL > Share > Add to Home Screen > 'MIMO Demo'.
7. Borrowed Wisdom draft section: use [your URL]/Borrowed_Wisdom_MIMO_Section.html.

IMPORTANT
- Do not upload any .env, Supabase keys, Morgan Stanley CSV, or other financial data.
- Do not replace the existing mimo-dominic-private-pilot service or its app.py.
- Narration uses browser speech voices. Microsoft Zira is preferred on Windows but is not available on iPhones.
- Audio must be started by a user tap in Safari.
- This package is ready to upload, but creating the live Render URL is a separate deployment step.
