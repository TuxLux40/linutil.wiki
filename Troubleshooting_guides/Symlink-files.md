A symbolic link, also known as a symlink or soft link, is a special type of file that points to another file or directory. Symbolic links are commonly used to create shortcuts or aliases for files or directories located in the file system.

In this guide, we will cover how to use the `ln` command to create symbolic links.

## **Links Types**

There are two types of links in Linux/UNIX systems:

* **Hard links** . You can think of a hard link as an additional name for an existing file. Hard links are linking two or more file names with the same [inode](https://en.wikipedia.org/wiki/Inode) . You can only create hard links for directories and files located on the same filesystem or partition. One file can have one or more hard links.
* **Soft links** . A symbolic link, also referred to as a soft link, is a type of file that acts as a reference to another file or directory in the file system. It is comparable to a shortcut in the Windows operating system, as it allows you to access a file or directory from a different location without creating a copy of it. Symbolic links are useful for organizing files, as well as for making it easier to access frequently used files or directories. Unlike a hard link, a symbolic link can point to a file or directory on a different partition or filesystem.

## **How to Use the `ln` Command**

`ln` is a command-line utility for creating links between files. By default, the `ln` command creates hard links. To create a symbolic link, use the `-s` (`--symbolic`) option.

The `ln` command syntax for creating symbolic links is as follows:

`ln -s [OPTIONS] FILE LINK`
Copy

* If both the `FILE` and `LINK` are given, `ln` will create a link from the file specified as the first argument (`FILE`) to the file specified as the second argument (`LINK`).
* If only one file is given as an argument or the second argument is a dot (`.`), `ln` will create a link to that file in the [current working directory](https://linuxize.com/post/current-working-directory/) . The symlink will have the same name as the file it points to.

By default, on success, `ln` doesn’t produce any output and returns zero.

## **Creating Symlink To a File**

To create a symbolic link to a given file, open your terminal and type:

`ln -s source_file symbolic_link`
Copy

Replace `source_file` with the name of the existing file for which you want to create the symbolic link and `symbolic_link` with the name of the symbolic link.

The `symbolic_link` parameter is optional. If you do not specify the symbolic link, the `ln` command will create a new link in your current directory:

In the following example, we are creating a symbolic link named `my_link.txt` to a file named `my_file.txt`:

```
ln -s my_file.txt my_link.txtCopy
```

To verify that the symlink was successfully created, use the [`ls`](https://linuxize.com/post/how-to-list-files-in-linux-using-the-ls-command/) command:

```
ls -l my_link.txtCopy
```

The output will look something like this:

```
lrwxrwxrwx 1 linuxize users  4 Nov  2 23:03  my_link.txt -> my_file.txt
Copy
```

The `l` character is a file type flag that represents a symbolic link. The `->` symbol shows the file the symlink points to.

## **Creating Symlinks To a Directory**

The command for creating a symbolic link to a directory is the same as when creating a symbolic link to a file. Specify the directory name as the first parameter and the symlink as the second parameter.

For example, if you want to create a symbolic link from the `/mnt/my_drive/movies` directory to the `~/my_movies` directory you would run:

```
ln -s /mnt/my_drive/movies ~/my_movies
Copy
```

## **Overwriting Symlinks**

If you attempt to create a [symbolic link that already exists](https://linuxize.com/post/bash-check-if-file-exists/) , the `ln` command will output an error message.

```
ln -s my_file.txt my_link.txtCopy
```

```
ln: failed to create symbolic link 'my_link.txt': File exists
Copy
```

To overwrite the destination path of the symlink, use the `-f` (`--force`) option.

```
ln -sf my_file.txt my_link.txtCopy
```

## **Removing Symlinks**

To [delete/remove symbolic links](https://linuxize.com/post/how-to-remove-symbolic-links-in-linux/) , use either the `unlink` or `rm` command.

The syntax of the [`unlink`](https://linuxize.com/post/unlink-command-in-linux/) is very simple:

`unlink symlink_to_remove`
Copy

Removing a symbolic link using the [`rm`](https://linuxize.com/post/rm-command-in-linux/) command is the same as when removing a file:

`rm symlink_to_remove`
Copy

No matter which command you use, when removing a symbolic link do not append the `/` trailing slash at the end of its name.

If you delete or move the source file to a different location, the symbolic file will be left dangling (broken) and should be removed.

## **Conclusion**

To create a symbolic link in Linux, use the `ln` command with the `-s` option.

For more information about the `ln` command, visit the [ln man](http://man7.org/linux/man-pages/man1/ln.1.html) page or type `man ln` in your terminal.

## References

[Linuxize.com](https://linuxize.com/tags/ln/)
