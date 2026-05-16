# DIP_SkinDiseaseDetection
A Digital Image Processing (DIP) project for detecting and analyzing skin diseases using image preprocessing, segmentation, feature extraction, and classification techniques.


% =========================================================================
%   SKIN DISEASE DETECTION SYSTEM — MATLAB GUI
%   HOW TO RUN:  >> SkinDiseaseGUI
%   REQUIREMENTS: Image Processing Toolbox
% =========================================================================

function SkinDiseaseGUI()
    clc;

    fig = figure('Name','Skin Disease Detection System', ...
                 'NumberTitle','off','MenuBar','none','ToolBar','none', ...
                 'Units','normalized','OuterPosition',[0 0 1 1], ...
                 'Color',[0.10 0.55 0.75],'Resize','on', ...
                 'CloseRequestFcn', @exitCallback);

    %% Title
    uicontrol(fig,'Style','text','String','SKIN DISEASE DETECTION SYSTEM',...
        'Units','normalized','Position',[0.05 0.93 0.90 0.05],...
        'BackgroundColor',[0.85 0.10 0.10],'ForegroundColor','white',...
        'FontSize',16,'FontWeight','bold','HorizontalAlignment','center');

    %% Left Panel Buttons
    leftPanel = uipanel(fig,'Units','normalized','Position',[0.01 0.05 0.16 0.86],...
        'BackgroundColor',[0.85 0.10 0.10],'BorderType','none');

    btnStyle = {'Style','pushbutton','Units','normalized',...
                'FontSize',12,'FontWeight','bold',...
                'ForegroundColor',[0.1 0.1 0.1],'BackgroundColor',[1.0 0.85 0.0]};

    uicontrol(leftPanel,btnStyle{:},'String','Select Input Image',...
        'Position',[0.08 0.78 0.84 0.10],'Callback',@selectImageCallback);
    uicontrol(leftPanel,btnStyle{:},'String','Detection',...
        'Position',[0.08 0.62 0.84 0.10],'Callback',@detectionCallback);
    uicontrol(leftPanel,btnStyle{:},'String','Reset',...
        'Position',[0.08 0.46 0.84 0.10],'Callback',@resetCallback);
    uicontrol(leftPanel,btnStyle{:},'String','Exit',...
        'Position',[0.08 0.30 0.84 0.10],'Callback',@exitCallback);

    uicontrol(leftPanel,'Style','text',...
        'String',sprintf('Project:\nEarly Skin Disease\nDetection Using\nDigital Image\nProcessing\n\nCivil Engg\nOpen Elective'),...
        'Units','normalized','Position',[0.05 0.02 0.90 0.24],...
        'BackgroundColor',[0.85 0.10 0.10],'ForegroundColor','white',...
        'FontSize',9,'FontWeight','bold','HorizontalAlignment','center');

    %% Image Axes
    axInput   = makeAx(fig,[0.19 0.55 0.22 0.32],'Input Image');
    axEnhance = makeAx(fig,[0.43 0.55 0.22 0.32],'Enhancement');
    axOutput  = makeAx(fig,[0.67 0.55 0.22 0.32],'Output Image');
    axGray    = makeAx(fig,[0.19 0.20 0.22 0.30],'Gray Conversion');
    axFilter  = makeAx(fig,[0.43 0.20 0.22 0.30],'Filtered Image');
    axSeg     = makeAx(fig,[0.67 0.20 0.22 0.30],'Segmented Image');

    %% Result Panel
    uicontrol(fig,'Style','text','String','DETECTION RESULT',...
        'Units','normalized','Position',[0.19 0.12 0.70 0.05],...
        'BackgroundColor',[0.85 0.10 0.10],'ForegroundColor','white',...
        'FontSize',13,'FontWeight','bold','HorizontalAlignment','center');

    resultText = uicontrol(fig,'Style','text',...
        'String','--- Select an image and click Detection ---',...
        'Units','normalized','Position',[0.19 0.06 0.70 0.055],...
        'BackgroundColor','white','ForegroundColor',[0.10 0.40 0.80],...
        'FontSize',14,'FontWeight','bold','HorizontalAlignment','center');

    %% Status Bar
    statusText = uicontrol(fig,'Style','text','String','Status: Ready',...
        'Units','normalized','Position',[0.01 0.01 0.98 0.03],...
        'BackgroundColor',[0.15 0.15 0.15],'ForegroundColor',[0.0 1.0 0.5],...
        'FontSize',9,'HorizontalAlignment','left');

    %% Store handles
    handles.fig        = fig;
    handles.axInput    = axInput;
    handles.axEnhance  = axEnhance;
    handles.axGray     = axGray;
    handles.axFilter   = axFilter;
    handles.axSeg      = axSeg;
    handles.axOutput   = axOutput;
    handles.resultText = resultText;
    handles.statusText = statusText;
    handles.imgLoaded  = false;
    handles.origImg    = [];
    guidata(fig, handles);

    % ================================================================
    %                         CALLBACKS
    % ================================================================

    function selectImageCallback(~,~)
        handles = guidata(fig);
        [fname, fpath] = uigetfile(...
            {'*.jpg;*.jpeg;*.png;*.bmp','Image Files'},'Select Skin Image');
        if isequal(fname,0), return; end

        img = imread(fullfile(fpath,fname));
        img = imresize(img,[128 128]);
        if size(img,3)==1,  img = repmat(img,[1 1 3]); end
        if size(img,3)==4,  img = img(:,:,1:3);        end

        handles.origImg   = img;
        handles.imgLoaded = true;
        guidata(fig,handles);

        axes(handles.axInput); imshow(img);
        title(handles.axInput,'Input Image','Color','w','FontWeight','bold');
        handles.resultText.String = '--- Click Detection to Analyze ---';
        handles.resultText.ForegroundColor = [0.3 0.3 0.3];
        handles.statusText.String = ['  Status: Image loaded — ' fname];
        handles.statusText.ForegroundColor = [0 1 0.5];
        drawnow;
    end

    % ----------------------------------------------------------------
    function detectionCallback(~,~)
        handles = guidata(fig);
        if ~handles.imgLoaded
            msgbox('Please select an image first!','Warning','warn');
            return;
        end

        img = handles.origImg;

        % STEP 1 — Enhancement
        handles.statusText.String = '  Status: Step 1/5 — Enhancing...';
        handles.statusText.ForegroundColor = [1 1 0]; drawnow;
        imgEnh = doEnhance(img);
        axes(handles.axEnhance); imshow(imgEnh);
        title(handles.axEnhance,'Enhancement','Color','w','FontWeight','bold'); drawnow;

        % STEP 2 — Grayscale
        handles.statusText.String = '  Status: Step 2/5 — Grayscale...'; drawnow;
        imgGray = rgb2gray(imgEnh);
        axes(handles.axGray); imshow(imgGray);
        title(handles.axGray,'Gray Conversion','Color','w','FontWeight','bold'); drawnow;

        % STEP 3 — Filter
        handles.statusText.String = '  Status: Step 3/5 — Filtering...'; drawnow;
        imgFilt = doFilter(imgGray);
        axes(handles.axFilter); imshow(imgFilt);
        title(handles.axFilter,'Filtered Image','Color','w','FontWeight','bold'); drawnow;

        % STEP 4 — Segment
        handles.statusText.String = '  Status: Step 4/5 — Segmenting...'; drawnow;
        [mask, imgSeg] = doSegment(imgEnh);
        axes(handles.axSeg); imshow(imgSeg);
        title(handles.axSeg,'Segmented Image','Color','w','FontWeight','bold'); drawnow;

        % STEP 5 — Classify
        handles.statusText.String = '  Status: Step 5/5 — Classifying...'; drawnow;
        [label, conf] = doClassify(imgEnh, imgGray, mask);

        % Output overlay with red boundary
        overlayImg = img;
        bnd = bwperim(mask);
        rCh=overlayImg(:,:,1); rCh(bnd)=255; overlayImg(:,:,1)=rCh;
        gCh=overlayImg(:,:,2); gCh(bnd)=0;   overlayImg(:,:,2)=gCh;
        bCh=overlayImg(:,:,3); bCh(bnd)=0;   overlayImg(:,:,3)=bCh;
        axes(handles.axOutput); imshow(overlayImg);
        title(handles.axOutput,'Output Image','Color','w','FontWeight','bold'); drawnow;

        % ---- DISPLAY DISEASE NAME IN WHITE RESULT BOX ----
        handles.resultText.String          = sprintf('%s  (%.0f%% confidence)', label, conf);
        handles.resultText.ForegroundColor = getColor(label);
        handles.resultText.BackgroundColor = [1 1 1];

        handles.statusText.String = ['  Status: DONE — Detected: ' label];
        handles.statusText.ForegroundColor = [0 1 0.4];
        guidata(fig,handles);
        drawnow;

        msgbox(sprintf('Detection Complete!\n\nDisease    : %s\nConfidence : %.0f%%',...
               label, conf),'Result','help');
    end

    % ----------------------------------------------------------------
    function resetCallback(~,~)
        handles = guidata(fig);
        allAx = {handles.axInput,handles.axEnhance,handles.axGray,...
                 handles.axFilter,handles.axSeg,handles.axOutput};
        titles = {'Input Image','Enhancement','Gray Conversion',...
                  'Filtered Image','Segmented Image','Output Image'};
        for k=1:numel(allAx)
            cla(allAx{k});
            title(allAx{k},titles{k},'Color','w','FontWeight','bold');
        end
        handles.resultText.String          = '--- Select an image and click Detection ---';
        handles.resultText.ForegroundColor = [0.3 0.3 0.3];
        handles.imgLoaded = false;
        handles.origImg   = [];
        guidata(fig,handles);
        handles.statusText.String = '  Status: Reset. Ready.';
        handles.statusText.ForegroundColor = [0 1 0.5];
        drawnow;
    end

    % ----------------------------------------------------------------
    function exitCallback(~,~)
        ch = questdlg('Exit?','Exit','Yes','No','No');
        if strcmp(ch,'Yes'), delete(fig); end
    end

end % END SkinDiseaseGUI


% ================================================================
%                   PROCESSING FUNCTIONS
% ================================================================

function ax = makeAx(fig, pos, ttl)
    ax = axes(fig,'Units','normalized','Position',pos);
    set(ax,'XTick',[],'YTick',[],'Box','on','LineWidth',2,'XColor','r','YColor','r');
    title(ax,ttl,'Color','white','FontSize',11,'FontWeight','bold');
end

% ----------------------------------------------------------------
function out = doEnhance(img)
    d = im2double(img);
    for k=1:3, d(:,:,k) = medfilt2(d(:,:,k),[3 3]); end
    img2 = im2uint8(d);
    lab  = rgb2lab(img2);
    lab(:,:,1) = adapthisteq(lab(:,:,1)./100).*100;
    out  = im2uint8(lab2rgb(lab));
end

% ----------------------------------------------------------------
function out = doFilter(grayImg)
    h   = fspecial('log',9,1.5);
    lg  = imfilter(double(grayImg),h,'replicate');
    lgn = mat2gray(abs(lg));
    combined = min(255, double(grayImg) + lgn*60);
    out = imadjust(uint8(combined));
end

% ----------------------------------------------------------------
function [mask, segImg] = doSegment(imgEnh)
    hsv  = rgb2hsv(imgEnh);
    sat  = hsv(:,:,2);
    lv   = graythresh(sat);
    mask = imbinarize(sat, max(lv,0.05));

    se   = strel('disk',5);
    mask = imclose(mask,se);
    mask = imfill(mask,'holes');
    mask = bwareaopen(mask,50);

    cc = bwconncomp(mask);
    if cc.NumObjects > 1
        areas = cellfun(@numel,cc.PixelIdxList);
        [~,id] = max(areas);
        mask = false(size(mask));
        mask(cc.PixelIdxList{id}) = true;
    end
    if ~any(mask(:)), mask = true(size(sat)); end

    segImg = imgEnh;
    for k=1:3
        ch=segImg(:,:,k); ch(~mask)=0; segImg(:,:,k)=ch;
    end
end

% ----------------------------------------------------------------
function [label, conf] = doClassify(imgEnh, grayImg, mask)

    d   = im2double(imgEnh);
    hsv = rgb2hsv(imgEnh);

    % Mean color values inside lesion
    Rm = meanMasked(d(:,:,1),   mask);
    Gm = meanMasked(d(:,:,2),   mask);
    Bm = meanMasked(d(:,:,3),   mask);
    Sm = meanMasked(hsv(:,:,2), mask);
    Vm = meanMasked(hsv(:,:,3), mask);

    % GLCM — fast single offset
    gm   = grayImg; gm(~mask)=0;
    glcm = graycomatrix(gm,'Offset',[0 1],'NumLevels',8,'GrayLimits',[]);
    glcm = double(glcm)./(sum(double(glcm(:)))+eps);
    energy   = sum(glcm(:).^2);
    [nr,nc]  = size(glcm);
    contrast = 0;
    for i=1:nr
        for j=1:nc
            contrast = contrast + (i-j)^2 * glcm(i,j);
        end
    end

    % Shape
    rp = regionprops(mask,'Eccentricity','Solidity','Perimeter','Area');
    if isempty(rp)
        ecc=0.5; sol=0.85; circ=0.65;
    else
        ecc  = rp(1).Eccentricity;
        sol  = rp(1).Solidity;
        area = rp(1).Area + eps;
        per  = rp(1).Perimeter + eps;
        circ = min(1, (4*pi*area)/(per^2));
    end

    % Score each class
    sc = zeros(1,5);

    % 1 MELANOMA — dark, irregular, asymmetric
    if Vm < 0.45,       sc(1)=sc(1)+25; end
    if ecc > 0.65,      sc(1)=sc(1)+20; end
    if circ < 0.70,     sc(1)=sc(1)+20; end
    if sol  < 0.85,     sc(1)=sc(1)+20; end
    if Sm   > 0.30,     sc(1)=sc(1)+15; end

    % 2 ECZEMA — red, rough, high contrast
    if Rm > Gm && Rm > Bm, sc(2)=sc(2)+30; end
    if contrast > 0.30,    sc(2)=sc(2)+25; end
    if Sm > 0.35,          sc(2)=sc(2)+25; end
    if energy < 0.15,      sc(2)=sc(2)+20; end

    % 3 PSORIASIS — bright, white-pink, scaly
    if Vm > 0.65,              sc(3)=sc(3)+25; end
    if energy > 0.20,          sc(3)=sc(3)+25; end
    if Rm > 0.55 && Gm > 0.50, sc(3)=sc(3)+25; end
    if sol  > 0.88,            sc(3)=sc(3)+25; end

    % 4 ACNE — round, red, bright
    if circ > 0.75,  sc(4)=sc(4)+30; end
    if Rm > Gm,      sc(4)=sc(4)+25; end
    if ecc < 0.55,   sc(4)=sc(4)+25; end
    if Vm  > 0.50,   sc(4)=sc(4)+20; end

    % 5 NORMAL — uniform, smooth, low contrast
    if energy   > 0.30, sc(5)=sc(5)+30; end
    if contrast < 0.15, sc(5)=sc(5)+30; end
    if Sm       < 0.25, sc(5)=sc(5)+20; end
    if sol      > 0.92, sc(5)=sc(5)+20; end

    classes  = {'MELANOMA','ECZEMA','PSORIASIS','ACNE','NORMAL'};
    [mx,idx] = max(sc);
    label    = classes{idx};
    conf     = min(95, max(55, (mx/(sum(sc)+eps))*100));
end

% ----------------------------------------------------------------
function v = meanMasked(chan, mask)
    px = chan(mask);
    if isempty(px), v = mean(chan(:)); else, v = mean(px); end
end

% ----------------------------------------------------------------
function col = getColor(label)
    switch upper(strtrim(label))
        case 'MELANOMA',  col=[0.85 0.10 0.10];
        case 'ECZEMA',    col=[0.85 0.45 0.00];
        case 'PSORIASIS', col=[0.75 0.60 0.00];
        case 'ACNE',      col=[0.10 0.45 0.85];
        otherwise,        col=[0.10 0.65 0.10];
    end
end
