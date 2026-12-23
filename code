[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$OutputEncoding = [System.Text.Encoding]::UTF8

try {
    [Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12
} catch {}

$BaseRaw = "https://raw." + "githubusercontent.com"
$RepoPath = "/anhduytan2000-netizen/Mas-V/main/code"
$ScriptUrl = $BaseRaw + $RepoPath
$MasWebUrl = "https://get." + "activated.win"

function Test-IsAdmin {
    $identity = [Security.Principal.WindowsIdentity]::GetCurrent()
    $principal = New-Object Security.Principal.WindowsPrincipal($identity)
    return $principal.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
}

function Wait-Key {
    [void](Read-Host "Nhấn Enter để tiếp tục...")
}

function Confirm-Action {
    param([string]$Message)
    $ans = (Read-Host " $Message (Y/N)").Trim().ToUpper()
    if ($ans -ne "Y") {
        Write-Host "`n[ĐÃ HỦY] Quay lại menu." -ForegroundColor Cyan
        Wait-Key
        return $false
    }
    return $true
}

if (-not (Test-IsAdmin)) {
    $argList = @(
        "-NoProfile"
        "-ExecutionPolicy", "Bypass"
        "-Command", "[Console]::OutputEncoding = [System.Text.Encoding]::UTF8; irm '$ScriptUrl' | iex"
    )
    Start-Process -FilePath "powershell.exe" -ArgumentList $argList -Verb RunAs
    return
}

function Get-MasScriptContent {
    param([string]$Uri)
    try {
        $content = Invoke-RestMethod -Uri $Uri -ErrorAction Stop
        if ($content -is [string] -and -not [string]::IsNullOrWhiteSpace($content)) {
            return $content
        }
    } catch {
        Write-Host " -> Kết nối trực tiếp lỗi, đang thử DoH..." -ForegroundColor DarkYellow
    }

    $dohUrl = "https://1.1." + "1.1/dns-query"
    $curlOut = & curl.exe -fsSL --doh-url $dohUrl $Uri 2>$null
    if ($LASTEXITCODE -eq 0 -and -not [string]::IsNullOrWhiteSpace($curlOut)) {
        return ($curlOut | Out-String)
    }
    return $null
}

function Run-RamActivation {
    param (
        [string]$TargetName,
        [string]$MasArg = ""
    )
    Clear-Host
    Write-Host "=== $TargetName ===" -ForegroundColor Yellow
    if (-not (Confirm-Action "Xác nhận chạy $TargetName trên RAM?")) { return }

    $scriptCode = Get-MasScriptContent -Uri $MasWebUrl
    if (-not [string]::IsNullOrWhiteSpace($scriptCode)) {
        try {
            $sb = [scriptblock]::Create($scriptCode)
            if ([string]::IsNullOrWhiteSpace($MasArg)) { & $sb } else { & $sb $MasArg }
            Write-Host "`n[THÀNH CÔNG] Đã hoàn tất $TargetName!" -ForegroundColor Green
            if ($MasArg -eq "/HWID") {
                Start-Process -FilePath "wscript.exe" -ArgumentList "//nologo `"$env:windir\system32\slmgr.vbs`" /xpr"
            }
        } catch {
            Write-Host "`n[LỖI] $($_.Exception.Message)" -ForegroundColor Red
        }
    } else {
        Write-Host "`n[LỖI] Không tải được script MAS." -ForegroundColor Red
    }
    Wait-Key
}

function Check-WindowsLicense {
    Clear-Host
    Write-Host "=== KIỂM TRA BẢN QUYỀN WINDOWS ===" -ForegroundColor Yellow
    if (-not (Confirm-Action "Mở bảng kiểm tra bản quyền Windows (slmgr /xpr)?")) { return }
    Start-Process -FilePath "wscript.exe" -ArgumentList "//nologo `"$env:windir\system32\slmgr.vbs`" /xpr"
    Wait-Key
}

function Check-OfficeWMI {
    Clear-Host
    Write-Host "=== KIỂM TRA BẢN QUYỀN OFFICE (WMI) ===" -ForegroundColor Yellow
    if (-not (Confirm-Action "Quét và kiểm tra bản quyền Office qua WMI?")) { return }

    $officeLicenses = Get-CimInstance -ClassName SoftwareLicensingProduct -ErrorAction SilentlyContinue |
        Where-Object { $_.Name -like "*Office*" -and -not [string]::IsNullOrWhiteSpace($_.PartialProductKey) }

    if ($officeLicenses) {
        foreach ($lic in $officeLicenses) {
            $statusText = switch ($lic.LicenseStatus) {
                0 { "Chưa kích hoạt (Unlicensed)" }
                1 { "Đã kích hoạt vĩnh viễn (Licensed)" }
                2 { "Dùng thử (OOBGrace)" }
                3 { "Hết hạn dùng thử (OOTGrace)" }
                4 { "Gia hạn (NonGenuineGrace)" }
                5 { "Thông báo hết hạn (Notification)" }
                6 { "Gia hạn mở rộng (ExtendedGrace)" }
                default { "Khác ($($lic.LicenseStatus))" }
            }
            Write-Host "Gói       : $($lic.Name)" -ForegroundColor Cyan
            Write-Host "Key cuối  : $($lic.PartialProductKey)" -ForegroundColor White
            Write-Host "Trạng thái: $statusText" -ForegroundColor Green
            Write-Host "--------------------------------------------" -ForegroundColor DarkGray
        }
    } else {
        Write-Host "`n[THÔNG BÁO] Không tìm thấy key Office nào." -ForegroundColor Cyan
    }
    Wait-Key
}

function Remove-WindowsKey {
    Clear-Host
    Write-Host "=== XÓA KEY WINDOWS ===" -ForegroundColor Red
    if (-not (Confirm-Action "Chắc chắn muốn xóa key Windows khỏi hệ thống và Registry?")) { return }

    $slmgr = Join-Path $env:windir "system32\slmgr.vbs"
    & cscript.exe //nologo $slmgr /upk
    & cscript.exe //nologo $slmgr /cpky
    Write-Host "`n[HOÀN TẤT] Đã xóa key Windows." -ForegroundColor Green
    Wait-Key
}

function Remove-OfficeWMI {
    Clear-Host
    Write-Host "=== XÓA KEY OFFICE (WMI) ===" -ForegroundColor Red
    $officeLicenses = Get-CimInstance -ClassName SoftwareLicensingProduct -ErrorAction SilentlyContinue |
        Where-Object { $_.Name -like "*Office*" -and -not [string]::IsNullOrWhiteSpace($_.PartialProductKey) }

    if (-not $officeLicenses) {
        Write-Host "`n[THÔNG BÁO] Không có key Office nào để xóa." -ForegroundColor Cyan
        Wait-Key
        return
    }

    foreach ($lic in $officeLicenses) {
        Write-Host " - $($lic.Name) (Key cuối: $($lic.PartialProductKey))" -ForegroundColor White
    }
    if (-not (Confirm-Action "Chắc chắn muốn xóa toàn bộ key Office liệt kê ở trên?")) { return }

    foreach ($lic in $officeLicenses) {
        try {
            Invoke-CimMethod -InputObject $lic -MethodName UninstallProductKey | Out-Null
            Write-Host " -> Đã gỡ: $($lic.Name)" -ForegroundColor Yellow
        } catch {
            Write-Host " -> Lỗi gỡ $($lic.Name): $($_.Exception.Message)" -ForegroundColor DarkYellow
        }
    }
    Write-Host "`n[HOÀN TẤT]" -ForegroundColor Green
    Wait-Key
}

function Check-LicenseDeepAudit {
    Clear-Host
    Write-Host "=== KIỂM TRA NGUỒN GỐC BẢN QUYỀN WINDOWS & OFFICE ===" -ForegroundColor Cyan
    if (-not (Confirm-Action "Chạy kiểm tra chi tiết OEM/KMS/BIOS mainboard & OSPP.VBS?")) { return }

    $p = Get-CimInstance SoftwareLicensingProduct -Filter "Name like 'Windows%' and PartialProductKey is not null" -ErrorAction SilentlyContinue | Select-Object -First 1
    if (-not $p) {
        Write-Host "`nKhong tim thay thong tin ban quyen Windows." -ForegroundColor Red
        Wait-Key
        return
    }

    $cs      = Get-CimInstance Win32_ComputerSystem -ErrorAction SilentlyContinue
    $mb      = Get-CimInstance Win32_BaseBoard -ErrorAction SilentlyContinue
    $bs      = Get-CimInstance Win32_BIOS -ErrorAction SilentlyContinue
    $kms     = $p.Description -match 'KMSCLIENT'
    $domain  = [bool]$cs.PartOfDomain
    $bios    = (Get-CimInstance SoftwareLicensingService -ErrorAction SilentlyContinue).OA3xOriginalProductKey
    $dacbiet = $p.Name -match 'IoT|LTSC|Enterprise'

    $kenh = switch -Regex ($p.Description) {
        'OEM_DM|OEM_COA|OEM_SLP' { "OEM (giay phep di kem may)" }
        'RETAIL'                 { "RETAIL (key mua le)" }
        'VOLUME_KMSCLIENT'       { "VOLUME KMS (doanh nghiep/KMS)" }
        'VOLUME_MAK'             { "VOLUME MAK (doanh nghiep)" }
        default                  { "Khong xac dinh" }
    }

    Write-Host ""
    Write-Host "San pham        : $($p.Name)"
    Write-Host "Key dang dung   : *****-*****-*****-*****-$($p.PartialProductKey)"
    Write-Host "Loai giay phep  : $kenh"
    Write-Host "Hang may        : $($cs.Manufacturer) - $($cs.Model)"
    Write-Host "Mainboard       : $($mb.Manufacturer) - $($mb.Product)"
    Write-Host "BIOS            : $($bs.Manufacturer) $($bs.SMBIOSBIOSVersion)"

    $bios5 = $null
    if ($bios) {
        $bios5 = $bios.Substring([Math]::Max(0, $bios.Length - 5))
        Write-Host "Key mainboard   : *****-*****-*****-*****-$bios5"
        if ($bios5 -eq $p.PartialProductKey) {
            Write-Host "So sanh         : Key dang dung KHOP key mainboard" -ForegroundColor Green
        } else {
            Write-Host "So sanh         : Key dang dung KHAC key mainboard" -ForegroundColor Yellow
        }
    } else {
        Write-Host "Key mainboard   : Khong co (nha san xuat khong nhung key)"
    }

    if ($p.LicenseStatus -eq 0) {
        Write-Host "Ket qua         : CHUA KICH HOAT BAN QUYEN" -ForegroundColor Red
    }
    elseif ($p.LicenseStatus -eq 1) {
        if ($kms -and -not $domain) {
            Write-Host "Ket qua         : Nghi ngo dung KMS/crack (kich hoat KMS ngoai domain)" -ForegroundColor Magenta
        }
        elseif ($kms -and $domain) {
            Write-Host "Ket qua         : Kich hoat qua KMS cua to chuc (cong ty/truong hoc)" -ForegroundColor Cyan
        }
        elseif ($bios -and $bios5 -eq $p.PartialProductKey) {
            Write-Host "Ket qua         : DA KICH HOAT CHINH HANG (key khop key mainboard)" -ForegroundColor Green
        }
        elseif ($bios -and $bios5 -ne $p.PartialProductKey) {
            Write-Host "Ket qua         : DA KICH HOAT nhung key KHAC key mainboard - khong xac dinh duoc nguon, hay kiem tra hoa don" -ForegroundColor Yellow
        }
        elseif ($dacbiet) {
            Write-Host "Ket qua         : DA KICH HOAT nhung la ban dac biet (IoT/LTSC/Enterprise) - khong xac dinh duoc nguon, hay kiem tra hoa don" -ForegroundColor Yellow
        }
        else {
            Write-Host "Ket qua         : DA KICH HOAT (nhieu kha nang chinh hang)" -ForegroundColor Green
        }
    }
    else {
        Write-Host "Ket qua         : Ban quyen co van de (ma trang thai $($p.LicenseStatus))" -ForegroundColor Yellow
    }

    Write-Host ""
    Write-Host "--- OFFICE ---"

    $ospp = @(
        "$env:ProgramFiles\Microsoft Office\Office16\OSPP.VBS",
        "${env:ProgramFiles(x86)}\Microsoft Office\Office16\OSPP.VBS",
        "$env:ProgramFiles\Microsoft Office\Office15\OSPP.VBS",
        "${env:ProgramFiles(x86)}\Microsoft Office\Office15\OSPP.VBS"
    ) | Where-Object { Test-Path $_ } | Select-Object -First 1

    if ($ospp) {
        $kq = & cscript.exe //nologo $ospp /dstatus 2>$null
        $kq | Where-Object { $_ -match "LICENSE NAME|LICENSE STATUS|Last 5 characters|REMAINING GRACE" } | ForEach-Object { Write-Host $_.Trim() }
        if (($kq -match "KMS") -and -not $domain) {
            Write-Host "Ket qua Office  : Nghi ngo dung KMS/crack" -ForegroundColor Magenta
        }
    } else {
        Write-Host "Khong tim thay Office (hoac dung tai khoan Microsoft 365, khong co key)."
    }

    Write-Host ""
    Wait-Key
}

$WinEdition = (Get-CimInstance -ClassName Win32_OperatingSystem -ErrorAction SilentlyContinue).Caption
$Host.UI.RawUI.WindowTitle = "MAS - Quản Lý & Kích Hoạt Trên RAM (anhduytan2000-netizen)"

while ($true) {
    Clear-Host
    Write-Host "___________________________________________________________________________" -ForegroundColor DarkGray
    Write-Host "    HỆ THỐNG KÍCH HOẠT & QUẢN LÝ KEY TRÊN RAM (anhduytan2000-netizen)" -ForegroundColor Green
    Write-Host "    OS: $WinEdition" -ForegroundColor Cyan
    Write-Host "___________________________________________________________________________" -ForegroundColor DarkGray
    Write-Host "    [1] Kích hoạt Windows (HWID)" -ForegroundColor Green
    Write-Host "    [2] Kích hoạt Office (Ohook)" -ForegroundColor Green
    Write-Host "    [3] Mở Menu gốc MAS"
    Write-Host "    [4] Kiểm tra bản quyền Windows (slmgr /xpr)" -ForegroundColor Yellow
    Write-Host "    [5] Quét & kiểm tra bản quyền Office (WMI)" -ForegroundColor Yellow
    Write-Host "    [6] Xóa key Windows" -ForegroundColor Red
    Write-Host "    [7] Quét & xóa key Office (WMI)" -ForegroundColor Red
    Write-Host "    [8] Kiểm tra nguồn gốc key (OEM/KMS/BIOS & OSPP.VBS)" -ForegroundColor Cyan
    Write-Host "    [0] Thoát" -ForegroundColor DarkYellow
    Write-Host ""

    $choice = (Read-Host "    Chọn (0-8)").Trim()
    switch ($choice) {
        "1" { Run-RamActivation -TargetName "Windows Vĩnh Viễn" -MasArg "/HWID" }
        "2" { Run-RamActivation -TargetName "Office Vĩnh Viễn" -MasArg "/Ohook" }
        "3" { Run-RamActivation -TargetName "Menu Gốc MAS" -MasArg "" }
        "4" { Check-WindowsLicense }
        "5" { Check-OfficeWMI }
        "6" { Remove-WindowsKey }
        "7" { Remove-OfficeWMI }
        "8" { Check-LicenseDeepAudit }
        "0" { return }
        default {
            Write-Host "Lựa chọn không hợp lệ!" -ForegroundColor Red
            Start-Sleep -Seconds 1
        }
    }
}
