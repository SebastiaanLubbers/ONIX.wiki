```xml
<xs:element name="AudienceRange">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="AudienceRangeQualifier" />
            <xs:element ref="AudienceRangePrecision" />
            <xs:element ref="AudienceRangeValue" />
            <xs:sequence minOccurs="0">
                <xs:element ref="AudienceRangePrecision" />
                <xs:element ref="AudienceRangeValue" />
            </xs:sequence>
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXAudienceRange](.attachments/ONIXAudienceRange.png)
