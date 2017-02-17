## One sentence

This lib allows you to create a mechanism of upgrading persistent storage up to current version and make it consistent with your current class layout.

## Details

The idea comes from SQL world. When you dealing with SQL databases, this is pretty straightforward and there are a lot of tools to automate it. Ideally a build process can craft an upgrade script by itself or might be assisted for complex upgrade scenarios. After each script, special table that contain version number is maintained. This allows you to upgrade client database of any version to the current class layout and eliminates need of keeping legacy fields in a class. A key to success of this scripting strategy is the fact that SQL scripts don't need a class, don't need you model library at all. It is all free and dynamic.

But 90% of applications don't need SQL, they just need simple object storage and probably have to read it one time while keeping all in RAM. So, I decided, why don't I create the similar upgrade thing for simple storage, like XML, XAML, Json, Protobuf?

## Quick example

Lorem ipsum