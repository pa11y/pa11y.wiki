
Section508
----------

- **Section508.A.Audio**  
  For multimedia containing audio only, ensure an alternative is available, such as a full text transcript.

- **Section508.A.Img.EmptyAltInLink**  
  Img element is the only content of the link, but is missing alt text. The alt text should describe the purpose of the link.

- **Section508.A.Img.NullAltWithTitle**  
  Img element with empty alt text must have absent or empty title attribute.

- **Section508.A.Img.Ignored**  
  Img element is marked so that it is ignored by Assistive Technology.

- **Section508.A.Img.MissingAlt**  
  Img element missing an alt attribute. Use the alt attribute to specify a short text alternative.

- **Section508.A.Img.GeneralAlt**  
  Ensure that the img element's alt text serves the same purpose and presents the same information as the image.

- **Section508.A.InputImage.MissingAlt**  
  Image submit button missing an alt attribute. Specify a text alternative that describes the button's function, using the alt attribute.

- **Section508.A.InputImage.GeneralAlt**  
  Ensure that the image submit button's alt text identifies the purpose of the button.

- **Section508.A.Area.MissingAlt**  
  Area element in an image map missing an alt attribute. Each area element must have a text alternative that describes the function of the image map area.

- **Section508.A.Area.GeneralAlt**  
  Ensure that the area element's text alternative serves the same purpose as the part of image map image it references.

- **Section508.A.Object.MissingBody**  
  Object elements must contain a text alternative after all other alternatives are exhausted.

- **Section508.A.Object.GeneralAlt**  
  Check that short (and if appropriate, long) text alternatives are available for non-text content that serve the same purpose and present the same information.

- **Section508.A.Applet.MissingBody**  
  Applet elements must contain a text alternative in the element's body, for browsers without support for the applet element.

- **Section508.A.Applet.MissingAlt**  
  Applet elements must contain an alt attribute, to provide a text alternative to browsers supporting the element but are unable to load the applet.

- **Section508.A.Applet.GeneralAlt**  
  Check that short (and if appropriate, long) text alternatives are available for non-text content that serve the same purpose and present the same information.

- **Section508.B.Video**  
  For multimedia containing video, ensure a synchronised audio description or text alternative for the video portion is provided.

- **Section508.B.Captions**  
  For multimedia containing synchronised audio and video, ensure synchronised captions are provided for the audio portion.

- **Section508.C.Colour**  
  Ensure that any information conveyed using colour alone is also available without colour, such as through context or markup.

- **Section508.D.Linearised**  
  Ensure that content is ordered in a meaningful sequence when linearised, such as when style sheets are disabled.

- **Section508.D.HiddenText**  
  If content is hidden and made visible using scripting (such as "click to expand" sections), ensure this content is readable when scripts and style sheets are disabled.

- **Section508.D.[msgCode]**  
  Semantic markup should be used to mark emphasised or special text so that it can be programmatically determined.

- **Section508.D.HeadingOrder**  
  The heading structure is not logically nested. This [Node name, eg. h2] element appears to be the primary document heading, so should be an h1 element.

- **Section508.D.HeadingOrder**  
  The heading structure is not logically nested. This [Node name, eg. h4] element should be an [Expected heading node name, eg. h2] to be properly nested.

- **Section508.G.TableHeaders**  
  This table has no headers. If this is a data table, ensure row and column headers are identified using th elements.

- **Section508.H.IncorrectHeadersAttr**  
  Incorrect headers attribute on this td element. Expected "[Expected list of IDs]" but found "[Actual list of IDs]".

- **Section508.H.MissingHeadersAttrs**  
  The relationship between td elements and their associated th elements is not defined. As this table has multiple levels of th elements, you must use the headers attribute on td elements.

- **Section508.H.MissingHeaderIds**  
  Not all th elements in this table contain an id attribute. These cells should contain ids so that they may be referenced by td elements headers attributes.'

- **Section508.H.IncompleteHeadersAttrs**  
  Not all td elements in this table contain a headers attribute. Each headers attribute should list the ids of all th elements associated with that cell.

- **Section508.I.Frames**  
  This [Node Name] element is missing title text. Frames should be titled with text that facilitates frame identification and navigation.

- **Section508.J.Flicker**  
  Check that no component of the content flickers at a rate of greater than 2 and less than 55 times per second.

- **Section508.K.AltVersion**  
  If this page cannot be made compliant, a text-only page with equivalent information or functionality should be provided. The alternative page needs to be updated in line with this page's content.

- **Section508.L.EmptyAnchorNoId**  
  Anchor element found with no link content and no name and/or ID attribute.

- **Section508.L.PlaceholderAnchor**  
  Anchor element found with link content, but no href, ID or name attribute has been supplied.

- **Section508.L.NoContentAnchor**  
  Anchor element found with a valid href attribute, but no link content has been supplied.

- **Section508.L.DblClick**  
  Ensure the functionality provided by double-clicking on this element is available through the keyboard.

- **Section508.L.MouseOver**  
  Ensure the functionality provided by mousing over this element is available through the keyboard; for instance, using the focus event.

- **Section508.L.MouseOut**  
  Ensure the functionality provided by mousing out of this element is available through the keyboard; for instance, using the blur event.

- **Section508.L.MouseMove**  
  Ensure the functionality provided by moving the mouse on this element is available through the keyboard.

- **Section508.L.MouseDown**  
  Ensure the functionality provided by mousing down on this element is available through the keyboard; for instance, using the keydown event.

- **Section508.L.MouseUp**  
  Ensure the functionality provided by mousing up on this element is available through the keyboard; for instance, using the keyup event.

- **Section508.M.PluginLink**  
  If external media requires a plugin or application to view, ensure a link is provided to a plugin or application that complies with Section 508 accessibility requirements for applications.

- **Section508.N.Errors**  
  If an input error is automatically detected in this form, check that the item(s) in error are identified and the error(s) are described to the user in text.

- **Section508.N.Labels**  
  Check that descriptive labels or instructions (including for required fields) are provided for user input in this form.

- **Section508.N.KeyboardNav**  
  Ensure that this form can be navigated using the keyboard and other accessibility tools.

- **Section508.O.SkipLinks**  
  Ensure that any common navigation elements can be bypassed; for instance, by use of skip links, header elements, or ARIA landmark roles.

- **Section508.O.NoSuchID**  
  This link points to a named anchor [ID] within the document, but no anchor exists with that name.

- **Section508.O.NoSuchIDFragment**  
  This link points to a named anchor [ID] within the document, but no anchor exists with that name in the fragment tested.

- **Section508.P.TimeLimit**  
  If a timed response is required on this page, alert the user and provide sufficient time to allow them to indicate that more time is required.

- **Section508.P.MetaRedirect**  
  Meta refresh tag used to redirect to another page, with a time limit that is not zero. Users cannot control this time limit.

- **Section508.P.MetaRefresh**  
  Meta refresh tag used to refresh the current page. Users cannot control the time limit for this refresh.

