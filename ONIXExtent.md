```xml
<xs:element name="Extent">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="ExtentType" />
            <xs:element ref="ExtentValue" minOccurs="0" />
            <xs:element ref="ExtentValueRoman" minOccurs="0" />
            <xs:element ref="ExtentUnit" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXExtent](.attachments/ONIXExtent.png)
