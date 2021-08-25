# `Path`
In the `Path` namespace are some helpfull helper function for creating paths.

To joins multiple folders together. Use the `kPathSeparator` to combine folder strings.

```C++
Path::Join(...path)
```

___

# `EFolder`

The folder is a very simple class to store a path to a directory not a specific file.
You can loop this directory and get some basic information.

Creating a folder is very simple;
```C++
EFolder folder(path, folderOptions); // Create virtual folder
```

##### `EFolderOptions`
- `EFolderOptions_CreateIfNotExist` Creates the directory if not exist

#### Getting usefull information

```C++
if (folder.Exist())
{
    // Folder exists on the disk
}

folder.GetFullPath(); // Absolute path to the folder
```

#### Iterating

For now the way to iterate through a directory is by using the `Iterator` function.
This returns a `std::filesystem::directory_iterator` which can be looped afterword.

```C++
for (const auto& path : folder.Iterator())
{
    // Path to file inside folder
}
```


---

# `EFile`

To init a virtual file just pass in a path. The path does not have to exist!
``` C++
EFile file(path);
```
#### Getting usefull information
```C++
file.GetFileExtension(); // Returns everything after the last "." eg. "png" or "jpeg"


file.GetFileName(); // Returns the filename without the extension


file.GetPath(); // Returns the path passed in the contructor


file.GetFullPath(); // Returns the absolute path of the file


file.Exist(); // Return wether the files exists on disk
```
#### Get the file type
You can check a file for some specific extensions. 
You can use this with an array of extensions in order to group files to some kind of filetype. Like "png, jpeg, tga, bmp..." all are images, so you can check quickly if a given `EFile` is and image.
``` C++
if (file.HasExtension({"png", "jpeg", "tga", ...}))
{
    // File is an image
}
```
## Read and Write
#### Read/Write String

Reading the `EFile` as string is very easy.
```C++
file.GetFileAsString(); // Reads complete file as string
```
Writing a string to memory is as simple.
```C++
file.SetFileAsString(someString); // Writes a string to memory
```

#### Read/Write bytes
When dealing with byte files the `EFile` offers a simple solution.
Just call `LoadToMemory` and the file content will be saved into the file object.
If you want to clear to memory of the `EFile` just call `DisposeMemory`. The memory will automatically be released when the `EFile` is destroyed.

```C++
file.LoadToMemory();

ESharedBuffer fileContent = file.GetBuffer(); // Returns a ESharedBuffer with the filecontent. !CAN BE EMPTY

// Parse the fileContent buffer
```

Writing memory uses the `ESharedBuffer` as well. You can use `SetFileBuffer` to change the file buffer in code. After that call `SaveBufferToDisk` for writing it to memory.
```C++
EShaderBuffer someData;
// ... create the data

file.SetFileBuffer(someData);
file.SaveBufferToDisk();
```

---

# `EFileCollection`

The file collection is a kind of zip file without compression.

To create a new `EFileCollection` just use the default constructor. No arguments needed.
```C++
EFileCollection fileCollection;
```

#### Modify collection

Adding files to the collection is very easy.
Just specify the path as `EString` and an `ESharedBuffer` with the content of the file.
```C++
fileCollection.AddFile(path, buffer);
```
Retrieving a file is as simple.
```C++
ESharedBuffer fileBuffer;
if (fileCollection.GetFileAt(path, &fileBuffer))
{
    // File was found and sotred in "fileBuffer"
}
```
#### Loop
The basic iterators to the `EString - ESharedBuffer` map are provided.
```C++
for (auto& pathFilePair : fileCollection)
{
    EString path = pathFilePair.first; // The path inside the collection
    ESharedBuffer fileContent = pathFilePair.second; // The buffer with the file content
}
```

#### Read/Write to disk

You can serialize the `EFileCollection` into an `ESharedBuffer` to store it in memory or send it to a server.

```C++
ESharedBuffer collectionBuffer = fileCollection.GetCompleteBuffer(); // Writes all files into a single buffer

// For saving the collection to disk

EFile saveToFileCollection(path);

saveToFileCollection.SetFileBuffer(collectionBuffer);

saveToFileCollection.SaveBufferToDisk();
```

Reading a file collection from disk is very easy.
`SetFromCompleteBuffer` will read a buffer and adds all found file to the `EFileCollection`.
```C++
// Read buffer from memory
EFile file(path);
file.LoadToMemory();

ESharedBuffer fileContent = file.GetBuffer();
if (fileContent.IsNull())
{
    fileCollection.SetFromCompleteBuffer(fileContent);
}
```