# Willkommen im HDF5 C-Sharp wiki(deutsch)!

Anleitung:

Zu beginn muss man die HDF5DotNet Bibliothek laden. Das machen wir über die NuGet-Paketen Verwaltung.
In das Suchfenster einfach den Namen der Bibliothek schreiben und ins Projekt einfügen.

Erstellen von einer HDF5 Datei:

`H5FileId fildId = H5F.create(fileName, H5F.CreateMode.ACC_TRUNC);`

Erstellen einer einer HDF5 Gruppe:

`String groupName;`

`Console.WriteLine("Wie solle Ihre Gruppe heissen?");`

`groupName = Console.ReadLine();`

`H5GroupId groupId = H5G.create(fildId, "/"+groupName);`

`H5G.close(groupId); `