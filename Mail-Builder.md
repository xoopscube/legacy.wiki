## XCube Core Mail Builder System

Provides a framework for modules to build and send notification emails.   
Modules should extend these classes to implement module-specific details   
like email subjects, body content, and recipient lists.   

Based on RegistMailBuilder by Kazuhisa Minato aka minahito, Core developer

## How to Use This in Your Module


1. Create a module-specific mail builder by extending one of the core builder classes  
   (e.g., `XCube_AdminNotificationMailBuilder` or `XCube_UserNotificationMailBuilder`).


Example for an admin notification:

```php
// /modules/yourmodule/class/YourModuleAdminMailBuilder.class.php
class YourModule_AdminMailBuilder extends XCube_AdminNotificationMailBuilder
{
   public function __construct()
   {
       // Pass your module's dirname to the parent constructor
       parent::__construct('yourmodule');
   }

  // REQUIRED: Implement setSubject using your module's language constants
   public function setSubject($object, $xoopsConfig)
       {
       // _MYMOD_ADMIN_NOTIFY_SUBJECT would be defined in yourmodule's language files
       $this->mMailer->setSubject(
           sprintf(
               _MYMOD_ADMIN_NOTIFY_SUBJECT,
               $object->getVar('title'), // Example
               $xoopsConfig['sitename']
           )
       );
   }

   // OPTIONAL: Override setBody to add more specific variables
   public function setBody($object, $xoopsConfig)
   {
       parent::setBody($object, $xoopsConfig); // Sets common XOOPS and admin vars

       // Add module-specific variables for your template
       $this->mMailer->assign('MYMODULE_FIELD', $object->getVar('my_field'));
       $this->mMailer->assign('MYMODULE_LINK', XOOPS_URL . '/modules/yourmodule/view.php?id=' . $object->getVar('id'));

       // You can also override variables set by parent::setBody if needed
       // For example, if the default ADMIN_OBJECT_URL is not suitable:
       // $this->mMailer->assign('ADMIN_OBJECT_URL', XOOPS_URL . '/modules/' . $this->mModuleName . '/admin/index.php?action=custom_view&id=' . $object->getVar('id'));
   }

   // OPTIONAL: Override setToUsers if the default admin group logic is not sufficient
   // public function setToUsers($object, $moduleConfig)
   // {
   //     // Custom logic to set recipients, or call parent for default behavior
   //     parent::setToUsers($object, $moduleConfig);
   // }

   // OPTIONAL: Override setTemplateName if 'admin_notification.tpl' is not desired
   // public function setTemplateName()
   // {
   //    $this->mMailer->setTemplate('my_custom_admin_template.tpl');
   // }
   }
```

2. Create email templates in your module's language directory:

   - `/modules/yourmodule/language/english/mail_template/admin_notification.tpl`
   - `/modules/yourmodule/language/english/mail_template/user_notification.tpl`   

   (Or whatever names you specify in `setTemplateName()`).


3. In your module's action class, use the Director and your custom Builder:

```php
   protected function _sendAdminNotification($object) // Example method
   {
       $root = XCube_Root::getSingleton();
       $xoopsConfig = $root->mContext->getXoopsConfig();
       // Assuming $this->mModuleConfig holds your module's preferences/configs
       // or pass an empty array if not used by your setToUsers or other methods.
       $moduleConfig = $this->mModuleConfig ?? [];

       // Create your module-specific builder
       $builder = new YourModule_AdminMailBuilder();

       // Create the director
       $director = new XCube_MailDirector($builder, $object, $xoopsConfig, $moduleConfig);
       $director->constructMail(); // Changed from contruct() to avoid PHP4 constructor conflict

       $mailer = $builder->getResult();
       if (!$mailer->send()) {
           // Log error: $mailer->getErrors();
           return false;
       }
       return true;
   }
```


4. Define necessary language constants in your module (e.g., '_MYMOD_ADMIN_NOTIFY_SUBJECT' )

---

## MailBuilder Class Generator 

The custom mail builder class generates a PHP class extending XCube_AdminNotificationMailBuilder,   
a basic email template for your notifications
and the required language definitions for your module.


### How to Use The MailBuilder class Form

1. Fill in the form fields with your desired values: 

**Module Name**     
The lowercase name of your module (e.g., "mymodule")

**Subject Language Constant**  
The language constant for email subjects

**Subject Default**  
Default subject text if language constant isn't defined

**Message Language Constant**  
The language constant for email messages

**Message Generic**  
Default message text if language constant isn't defined

**Template Name**  
Name of the email template file

**Admin Group Preference Key**  
Module preference key for admin group selection

**Extra Admin Emails**  
Additional email addresses to receive notifications

2. Click "Generate Code" to produce:  

   - PHP Class: The custom mail builder class extending XCube_AdminNotificationMailBuilder
   - Mail Template: A basic email template for your notifications
   - Language Constants: Required language definitions for your module

3. Copy the generated code to the appropriate files in your module:  

   - PHP Class: `/modules/yourmodule/admin/class/AdminNotificationMailBuilder.class.php`
   - Mail Template: `/modules/yourmodule/language/english/mail_template/admin_notification.tpl`
   - Language Constants: Add to `/modules/yourmodule/language/english/admin.php`

This generator follows the pattern used in the standard module's mail builder implementation,   
with customizable constants at the top of the class for easy configuration.