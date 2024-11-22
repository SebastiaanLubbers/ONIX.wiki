```xml
<xs:element name="EpubUsageConstraint">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="EpubUsageType" />
            <xs:element ref="EpubUsageStatus" />
            <xs:element ref="EpubUsageLimit" minOccurs="0" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXEpubUsageConstraint](.attachments/ONIXEpubUsageConstraint.png)
