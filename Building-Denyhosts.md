Download the repo to a tmp directory
```
cd /tmp
git clone https://github.com/denyhosts/denyhosts.git
```

Now we'll build an rpm package for RedHat/Cent
```
cd denyhosts
python setup.py bdist_rpm
cd dist
```

Now that we have an rpm package, we can create a .deb package
```
apt-get install alien
alien DenyHosts-3.x.x-x.noarch.rpm
ls | grep deb$
```

Now the RPM and DEB packages can be distributed