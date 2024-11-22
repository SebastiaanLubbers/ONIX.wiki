```xml
<xs:element name="Conference">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="ConferenceRole" minOccurs="0" />
            <xs:element ref="ConferenceName" />
            <xs:element ref="ConferenceAcronym" minOccurs="0" />
            <xs:element ref="ConferenceNumber" minOccurs="0" />
            <xs:element ref="ConferenceTheme" minOccurs="0" />
            <xs:element ref="ConferenceDate" minOccurs="0" />
            <xs:element ref="ConferencePlace" minOccurs="0" />
            <xs:element ref="ConferenceSponsor" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="Website" minOccurs="0" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXConference](.attachments/ONIXConference.png)
