സർട്ടിഫിക്കറ്റ് അപേക്ഷാ വെബ്സൈറ്റ്: Firebase-ൽ ഇടുന്ന വിധം
========================================================

എല്ലാം സൗജന്യ Spark പ്ലാനിൽ ചെയ്യാം. കാർഡ് വിവരങ്ങൾ നൽകേണ്ടതില്ല.
ഫയർബേസിലെ ബട്ടണുകളുടെ പേരിൽ ചെറിയ മാറ്റങ്ങൾ കണ്ടേക്കാം.

1. പ്രോജക്റ്റ് ഉണ്ടാക്കുക
   https://console.firebase.google.com തുറന്ന് Create a project അമർത്തുക.
   പേര് നൽകുക. ലഭിക്കുന്ന Project ID എഴുതി വയ്ക്കുക.

2. വെബ് ആപ്പ് ചേർക്കുക
   Project settings > General > Your apps > Web (</>) ചിഹ്നം.
   ഒരു പേര് നൽകുക. "Also set up Firebase Hosting" ടിക്ക് ചെയ്യുക. Register app.
   ബാക്കി ഘട്ടങ്ങൾ Next അമർത്തി കടക്കുക.

3. അഡ്മിൻ ലോഗിൻ
   Authentication > Get started > Sign-in method > Google > Enable > Save.

4. ഡാറ്റാബേസ്
   Firestore Database > Create database.
   Standard edition, Database ID (default), സ്ഥലം asia-south1 (Mumbai),
   Production mode എന്നിവ തിരഞ്ഞെടുക്കുക.

5. അഡ്മിന്റെ ഇമെയിൽ നൽകുക
   ഈ ഫോൾഡറിലെ firestore.rules എന്ന ഫയൽ Notepad-ൽ തുറക്കുക.
   YOUR-EMAIL@gmail.com മാറ്റി അഡ്മിന്റെ Gmail വിലാസം ചെറിയ അക്ഷരത്തിൽ
   എഴുതി സേവ് ചെയ്യുക. ഒന്നിലധികം പേരുണ്ടെങ്കിൽ:
   ['one@gmail.com', 'two@gmail.com']

6. സൈറ്റ് അപ്‌ലോഡ് ചെയ്യുക (കമ്പ്യൂട്ടറിൽ)
   https://nodejs.org ൽ നിന്ന് Node.js LTS ഇൻസ്റ്റാൾ ചെയ്യുക.
   zip ഫയൽ Extract ചെയ്യുക. firebase.json ഉള്ള ഫോൾഡർ തുറന്ന്
   മുകളിലെ വിലാസ ബാറിൽ cmd എന്ന് ടൈപ്പ് ചെയ്ത് Enter അമർത്തുക. തുടർന്ന്:

       npx firebase-tools login
       npx firebase-tools deploy --project PROJECT-ID

   PROJECT-ID എന്നിടത്ത് നിങ്ങളുടെ Project ID നൽകുക.
   അവസാനം Hosting URL കാണിക്കും: https://PROJECT-ID.web.app
   ഇതാണ് അപേക്ഷകർക്ക് നൽകേണ്ട ലിങ്ക്.

7. ആദ്യ ഉപയോഗം
   admin1 എന്ന് നൽകി അഡ്മിന്റെ Google അക്കൗണ്ട് തിരഞ്ഞെടുക്കുക.
   "ക്രമീകരണങ്ങൾ" എന്നതിൽ സ്ഥാപനത്തിന്റെ പേരും സർട്ടിഫിക്കറ്റ് തരങ്ങളും നൽകുക.

8. ലിങ്ക് പങ്കുവയ്ക്കും മുമ്പ് പരിശോധിക്കുക
   - user1 ആയി ഒരു പരീക്ഷണ അപേക്ഷ നൽകി, admin1 ആയി അനുവദിച്ചു നോക്കുക.
   - മറ്റൊരു Google അക്കൗണ്ടിൽ admin1 ശ്രമിക്കുക. "അഡ്മിൻ അനുമതിയില്ല" എന്ന് കാണണം.

firestore.rules ഫയൽ പിന്നീട് മാറ്റിയാൽ deploy കമാൻഡ് വീണ്ടും നൽകണം.
പരീക്ഷണ അപേക്ഷകൾ Firestore Database > applications ൽ നിന്ന് നീക്കം ചെയ്യാം.
