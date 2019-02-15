### googletest

    apt-get source googletest
    cd googletest-...
    echo "debian/tmp/usr/lib /usr" >> debian/googletest.install
    dpkg-buildpackage -us -uc
    sudo dpkg -i ../googletest_...
    sudo apt-mark hold googletest
