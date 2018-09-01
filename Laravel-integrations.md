The following are detailed procedures to do some **integrations of PanicHD in your Laravel App**. Beyond them, remember that you can replace easily any of the publishable files (views, translations and assets) that come with this package with your custom versions. You would just have to read Laravel official docs for that.


In this document:
- [Custom Member model](#custom-member-model): Replace PanicHD's member model with a customized one.

## Custom Member model
Following these steps, you will be able to:
- Use the table you want for PanicHD members
- Change the PanicHD's Member model behavior

**Configuration steps**
1. Create a new model file for PanicHD's Member. The recommended would be to have it under a new folder "PanicHD" in the "App" folder in your Laravel app, with the file name "Member.php" for a easier future location.
2. Make it extend PanicHD default Member model. If you don't know how to do that, you can copy [our file example](#example-of-a-custom-member-model-file). Remember to change it's namespace if you're going to put it in a different folder.
3. If you wanna set a different table than "users" for it, set it in the $table variable and uncomment it's line
4. Access PanicHD configuration > initial and edit the setting "member_model_class"
5. Type the namespace + file name without ".php" of your custom Member model. Using our example it would be "App\PanicHD\Member"

### Example of a custom Member model file

File path: App\PanicHD\Member.php

    <?php
        namespace App\PanicHD;
        
        use PanicHD\PanicHD\Models\Member as PanicHDMember;
        
        class Member extends PanicHDMember
        {
            // protected $table = "panichd_members";
        }
    ?>