# Enabling Directory Listing

To enable directory listing using .htaccess, you can add this line to your .htaccess file:

```apache
Options +Indexes
```

For a specific sub-directory only

```apache
<Directory "/path/to/directory">
    Options +Indexes
</Directory>
```

Customizing the directory listing appearance with these additional directives:

```apache
IndexOptions FancyIndexing         # Enables enhanced directory view
IndexOptions FoldersFirst          # Lists directories before files
IndexOptions NameWidth=*           # Full filename display
IndexOptions DescriptionWidth=*    # Full description display
IndexIgnore .htaccess .htpasswd    # Hide specific files from listing
```