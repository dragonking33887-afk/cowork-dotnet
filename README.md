# Badge face login, Windows .NET version

Here is a Windows .NET project in C# that handles this case. Opens coworking doors and desks with a face instead of a badge.

Members enrol once. The door reader sends a capture and gets back a member id or nothing.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Setup

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

Keep the engine files next to the built executable, or the service can't find them.

Fixes and questions are welcome. Open an issue if something breaks.
