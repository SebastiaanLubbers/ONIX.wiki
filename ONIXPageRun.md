```xml
<xs:element name="PageRun">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="FirstPageNumber" />
            <xs:element ref="LastPageNumber" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXPageRun](.attachments/ONIXPageRun.png)
