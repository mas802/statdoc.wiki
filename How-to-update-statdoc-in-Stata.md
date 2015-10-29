Within Stata you can easily update to the latest version of Statdoc by invoking:

```
adoupdate
```

You should then see whether there is an updated version of statdoc available if the following shows up:

```
statdoc at https://mas802.github.io/statdoc/ado:
package has been updated on server
```

If the url associate with this is not https://mas802.github.io/statdoc/ado you might have to run ```ado uninstall statdoc``` and do a fresh ```net install```. Otherwise you can just run:

```
adoupdate, update
```

