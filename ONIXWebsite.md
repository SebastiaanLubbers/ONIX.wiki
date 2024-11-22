```xml
<xs:element name="Website">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="WebsiteRole" minOccurs="0" />
            <xs:element ref="WebsiteDescription" minOccurs="0" />
            <xs:element ref="WebsiteLink" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXWebsite](.attachments/ONIXWebsite.png)
