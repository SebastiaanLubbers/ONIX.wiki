```xml
<xs:element name="Resource(Version)Feature">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="Resource(Version)FeatureType" />
            <xs:element ref="FeatureValue" minOccurs="0" />
            <xs:element ref="FeatureNote" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

|  |  |
|- |- |
| ![ONIXResourceFeature](.attachments/ONIXResourceFeature.png) | ![ONIXResourceVersionFeature](.attachments/ONIXResourceVersionFeature.png) |
|  |  |
