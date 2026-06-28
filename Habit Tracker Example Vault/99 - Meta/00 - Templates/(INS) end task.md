#### <% tp.date.now("HH:mm") %> End
Duration: <%*
const content = await tp.file.content;
const startMatch = content.match(/#### (\d{2}:\d{2}) Start/);

if (startMatch) {
    const startTime = moment(startMatch[1], "HH:mm");
    const endTime = moment(tp.date.now("HH:mm"), "HH:mm");
    const sessionDuration = moment.duration(endTime.diff(startTime));
    const sessionHours = parseFloat(sessionDuration.asHours().toFixed(2));

    // Robust frontmatter update
    const file = tp.file.find_tfile(tp.file.path(true));
    await app.fileManager.processFrontMatter(file, (fm) => {
        const current = parseFloat(fm["worktime"] || 0);
        fm["worktime"] = parseFloat((current + sessionHours).toFixed(2));
    });

    tR += `${sessionDuration.hours()}h ${sessionDuration.minutes()}m 
Will be added ${sessionHours} hours to the worktime property`;
} else {
    tR += "No header with 'Start' found!";
}
%>