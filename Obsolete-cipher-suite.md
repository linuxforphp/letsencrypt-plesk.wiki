![Chrome](https://cloud.githubusercontent.com/assets/1405188/11654386/e14029e6-9dad-11e5-8aeb-f8d03b03c6bd.png)

If browser shows that your connection to is encrypted using an obsolete cipher suite, that means your webserver should be configured:
```
plesk sbin pci_compliance_resolver --enable
```
Learn more in [PCI DSS guide](http://docs.plesk.com/en-US/12.5/advanced-administration-guide-linux/pci-dss-compliance/tune-plesk-to-meet-pci-dss-on-linux.65871/)
