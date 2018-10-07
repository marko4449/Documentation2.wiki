Step 1: Install the 32-bit version of Office Business

    Open Notepad on your computer.

    Copy and paste the following into a blank text file in Notepad:

    <Configuration>
      <Add OfficeClientEdition="32">
        <Product ID="O365BusinessRetail">
          <Language ID="en-us" />
        </Product>
      </Add>  
    </Configuration>

    Note: The <Language ID> in the code above is for the English version "en-us". You need to change what's between those quotes if you want to download Office in a different language. If you're not sure what that is, use the URL for this topic to see your language ID, for example, "support.office.com/<this is your language ID>/article". In the text you just copied, replace "en-us" in this line, <Language ID="your language ID" />.

    Save the file as installOfficeBusRet32.xml in the ODT folder.

    Click Start, type run, and then select the Run Desktop app to open it.

    In the Run dialog, type the following exactly as shown below.

        c:\odt\setup.exe /download installOfficeBusRet32.xml

    Click OK.

    If you see the User Account Control prompt that says, Do you want to allow this app to make changes to your device?, click OK.

    A blank dialog box appears with c:\ODT\setup.exe in the title bar. The Office installation files should start downloading to the ODT folder on your computer.

    It can take a while to finish downloading and it may look like nothing is happening while the files are downloading. You'll know the installation is complete once the dialog box closes on its own, and a new folder called Office appears in the ODT folder you created earlier.

    After the files have finished downloading, open the Run dialog box again. This time type the following.

        c:\odt\setup.exe /configure installOfficeBusRet32.xml

    Click OK.

    If you see the User Account Control prompt that says, Do you want to allow this app to make changes to your device?, click OK.

    The install should begin.